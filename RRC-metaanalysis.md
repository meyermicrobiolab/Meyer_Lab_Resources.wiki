# Analytical pipeline to prepare Resistance Research Consortium _Orbicella faveolata_ bacterial metagenomes for meta-analysis

## Starting files needed
* co-assembly of 45 coral colonies from the Coral ECA (ECA) - now called the Kristin Jacobs Coral Reef Ecosystem Conservation Area
* co-assembly of 44 coral colonies from the Lower Keys (FLK) - 3 of these colonies are _Orbicella franksi_
* directory of "noneuk" reads - sequencing reads that were previously mapped against the genomes of _Orbicella faveolata_ and algal symbiont genomes (_Breviolum_, _Cladicopium_, _Durisdinium_)

## Step 1: Classify and separate prokaryotic versus eukaryotic contigs in the co-assemblies
I installed EukRep on my mac first via conda following the instructions at https://github.com/patrickwest/EukRep

After successful installation, activate the conda environment PRIOR to executing the script
From your command line app (I use iTerm2):

`conda activate eukrep-env`

Record your version for papers

`EukRep --version`

I used EukRep 0.6.7.

Navigate to the main directory containing the coassemblies and execute EukRep. The input is the original coassembly and the output will be two new fastas - one containing the eukaryotic contigs and one containing the prokaryotic contigs.

`EukRep -i ECA_OFAV_MG_coassembly.final.contigs.fa -o ECA_euk.fa --prokarya ECA_prok.fa`

This coassembly was 2.9 GB. The EukRep took about 1 hour to run.

Count the number of contigs in each of the new fastas that EukRep created.

`grep -c "^>" ECA_euk.fa`

There were 167,184 eukaryotic contigs in the ECA coassembly. (20%)

`grep -c "^>" ECA_prok.fa`

There were 669,135 prokaryotic contigs in the ECA coassembly. (80%)

Now do the same for the FLK coassembly.

`EukRep -i FLK_OFAV_MG_coassembly_final.contigs.fa -o FLK_euk.fa --prokarya FLK_prok.fa`

`grep -c "^>" FLK_euk.fa`

There were 179,352 eukaryotic contigs in the FLK coassembly. (22%)

`grep -c "^>" FLK_prok.fa`

There were 641,290 prokaryotic contigs in the FLK coassembly. (78%)


## Step 2: Mapping the original "noneuk" reads to the eukaryotic contigs from EukRep and generating "noneuk2" reads from the reads that do not match to eukaryotic contigs.

This step will be conducted on hipergator. Starting files to upload to hipergator:
* ECA_euk.fa
* FLK_euk.fa
* fastas of genomes from the host and symbionts (used in first round): _Orbicella faveolata_ (GCA_001896105.1), _Breviolum_ (GCA_000507305.1), _Cladicopium_ (GCA_003297045.1), _Durisdinium_ (GCA_936970005.1, GCA_963969995.1)
* directory of "noneuk" reads - sequencing reads that were previously mapped against the genomes of _Orbicella faveolata_ and algal symbiont genomes (_Breviolum_, _Cladicopium_, _Durisdinium_) [Side quest: 5 samples were not in my dropbox folder for noneuk reads: 679, 1655, 1801, 2032, 2126; I located the raw reads and ran trimmomatic on those using Alli's settings of LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:50; mapping below will be using the quality-filtered reads rather than noneuk reads but I am using the original host and symbiont genomes in this second round of eukaryotic read removal]
* bash script below


```
#!/bin/bash
#SBATCH --job-name=bt2_%j
#SBATCH --output=bt2_%j.log
#SBATCH --error=bt2_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b


# first make one eukaryotic fasta for the bowtie index
cat ECA_euk.fa FLK_euk.fa GCA_*.fna > euk.fa

module load bowtie2
bowtie2-build -f euk.fa euk

# I am using Cynthia's loop

bowtie2
for read1 in $(cat FLK_1_reads.txt)
do 
    CORAL=$(echo "$read1" | awk -F'/' '{split($6, a, "_"); print a[1]}')
    bowtie2 -q --phred33 -x euk \
        -1 ${read1} \
        -2 /blue/juliemeyer/RRC_metaanalysis/noneuk1/${CORAL}_*_2.fastq.gz \
        -S ${CORAL}_noneuk.sam \
        --un-conc-gz /blue/juliemeyer/RRC_metaanalysis/noneuk2/${CORAL}_noneuk2_%.fastq.gz \
        -p 50
    rm ${CORAL}_noneuk.sam
done

bowtie2
for read1 in $(cat ECA_1_reads.txt)
do 
    CORAL=$(echo "$read1" | awk -F'/' '{split($6, a, "_"); print a[1]}')
    bowtie2 -q --phred33 -x euk \
        -1 ${read1} \
        -2 /blue/juliemeyer/RRC_metaanalysis/noneuk1/${CORAL}_*_2.fastq.gz \
        -S ${CORAL}_noneuk.sam \
        --un-conc-gz /blue/juliemeyer/RRC_metaanalysis/noneuk2/${CORAL}_noneuk2_%.fastq.gz \
        -p 50
    rm ${CORAL}_noneuk.sam
done

#### PARAMETER EXPLANATION ####
# -q reads are fastq
# -phred33 is the quality scoring
# --un-conc-gz makes the paired-end reads that DID NOT align write to the specified file. % will be replaced with either 1 or 2 for the corresponding read
# -x is the index for the eukaryotic contigs

#### FOR LOOP EXPLANATION ####
# I am looping through each line in a file "FLK_1_reads.txt", which lists the full paths to read1 files used for metagenome assemblies for Florida Keys samples. 
# These files paths are to the host/symbiont cleaned reads
# For each file path, I extract a variable, "CORAL", that corresponds to the coral ID. This happens by printing the file path and parsing it by "/", taking the 6th part of it (the file name), parsing that by an underscore and taking the first bit
# I tell bowtie to use both the forward and reverse reads. THe forward reads are specified with "read1"
# The reverse reads are specified as the file path and regular expressions (*) that fill in variable bits except the CORAL ID
# bowtie also outputs a sam file, that I will name based on the CORAL ID, but this isn't needed for downstream applications, so remove it
# Bowtie uses the --un-conc-gz flag to save paired end reads that did NOT align. I will include that flag and save all files to the same folder for ease of doing the co-assembly analyses. 
```


## Step 3: Gene-calling with Prodigal 

```
#!/bin/bash
#SBATCH --job-name=prodigal_%j
#SBATCH --output=prodigal_%j.log
#SBATCH --error=prodigal_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

module load prodigal/2.6.3
prodigal -v
 
mkdir /blue/juliemeyer/RRC_metaanalysis/prodigal_output
cd /blue/juliemeyer/RRC_metaanalysis/prodigal_output

prodigal -i /blue/juliemeyer/RRC_metaanalysis/FLK_OFAV_MG_coassembly_final.contigs.fa \
    -o FLK_OFAV_MG_coords.gff \
    -a FLK_OFAV_MG_pred.faa \
    -d FLK_OFAV_MG_pred.fna \
    -f gff \
    -p meta 

### PARAMETERS ###
# -i is input fasta file
# -o is output file
# -f gff is needed to make sure the output file is a gff not gbk
# -a is the output predicted protein translations
# -d is the nucleotide sequences of the predicted genes
# -p meta indicates that the input is a metagenome

prodigal -i /blue/juliemeyer/RRC_metaanalysis/ECA_OFAV_MG_coassembly.final.contigs.fa \
    -o ECA_OFAV_MG_coords.gff \
    -a ECA_OFAV_MG_pred.faa \
    -d ECA_OFAV_MG_pred.fna \
    -f gff \
    -p meta
```


## Step 4: Create a non-redundant set of protein sequences from the two co-assemblies with cd-hit

First, I prepared the input file for cd-hit on the command line. I'm going to edit the fasta headers (definition lines) to add the co-assembly name since they may have duplicate names. I did this in real time on the command line, rather than running it in the script to check that it was doing what I wanted.

`sed 's/>/>FLK_/g' FLK_OFAV_MG_pred.faa > FLK.faa`

Check that sed did what you wanted

`head FLK.faa`

Repeat for the ECA proteins

`sed 's/>/>ECA_/g' ECA_OFAV_MG_pred.faa > ECA.faa`

Combine the two annotated co-assemblies into one file for cd-hit

`cat prodigal_output/FLK.faa prodigal_output/ECA.faa > bothcoassemblyproteins.faa`

Now the protein file is ready for cd-hit as a bash script. See cd-hit usage options [here](https://github.com/weizhongli/cdhit/wiki/3.-User's-Guide).

```
#!/bin/bash
#SBATCH --job-name=cdhit_%j
#SBATCH --output=cdhit_%j.log
#SBATCH --error=cdhit_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=1-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

# one day limit to accomodate upcoming hipergator shutdown

module load cdhit/4.6.8
cd-hit -i bothcoassemblyproteins.faa -o RRC90 -c 0.9 -n 5 –d 0 -M 16000
```

Taking a look at the cd-hit output:

`grep -c "^>" RRC90`

3645171 clusters when clustered at 90%

Repeat at 100% identity to keep all unique proteins

`cd-hit -i bothcoassemblyproteins.faa -o RRC100 -c 1 -n 5 –d 0 -M 16000`

4004798 clusters when clustered at 100%




## Step 5: Assign taxonomy with mmseqs2

See mmseq2 options [here](https://github.com/soedinglab/MMseqs2)

```
#!/bin/bash
#SBATCH --job-name=mmseqs_%j
#SBATCH --output=mmseqs_%j.log
#SBATCH --error=mmseqs_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=10gb
#SBATCH --cpus-per-task=100
#SBATCH --partition=bigmem
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

# NOTE: need to use BIGMEM partion

module load mmseqs2/14
mkdir /blue/juliemeyer/RRC_metaanalysis/mmseqs_output/

mmseqs easy-taxonomy /blue/juliemeyer/RRC_metaanalysis/RRC100.faa \
    /data/reference/mmseqs/14/GTDB/GTDB \
    /blue/juliemeyer/RRC_metaanalysis/mmseqs_output/RRC100_tax \
    tempdir \
    --search-type 1 --tax-lineage 1 --threads 50 --compressed 1


# --search-type 1 indicates to do an amino acid search which matches the input file (.faa)
# --tax-lineage 1 will add a column with the full lineage names, prefixed with the first letter of the rank 
# --compressed 1 compresses the output, which can take up SO MANY GB
```

I used R to on the output from mmseqs2 to select only proteins classified as Bacteria

```
mmseqs<-read.table("RRC100_tax_lca.tsv",sep="\t",header=FALSE,quote="") #read in taxonomy output
names(mmseqs)<- c("protein_id", "taxonomy_id", "rank","taxonomy","lineage") #add header row
mmseqs2<-mmseqs[which(mmseqs$rank!='no rank'),] #remove rows with no assigned taxonomy
bacteria<-mmseqs2$protein_id #select only the column of contig ids
write.table(bacteria, "bacteria_proteins.txt",sep="\t",row.names=FALSE, col.names=FALSE) #write out list of bacterial protein ids

```

Open the file "bacteria_proteins.txt" with TextEdit and remove the quotations marks. Now use this list with seqtk to generate a new fasta file with only bacterial proteins




```
#!/bin/bash
#SBATCH --job-name=prodigal_%j
#SBATCH --output=prodigal_%j.log
#SBATCH --error=prodigal_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b


module load seqtk

#Extract sequences with names in file name.list, one sequence name per line:
seqtk subseq RRC100.faa bacteria_proteins.txt > RRC100_bacteria.faa
```


## Step 6: Annotate the bacterial proteins

### GhostKOALA for KEGG Orthology
**My preferred annotation for KEGG orthology is GhostKOALA** available only as a [web tool](https://www.kegg.jp/ghostkoala/). Submit .faa protein file using your academic email address.


### Eggnogg-mapper
will also provide KO annotations, but it is mapping to orthologous proteins that do not always correspond 1-to-1 with KO numbers, so the results will not be identical. Other annotation types from eggnogg-mapper are PFAMs, COG categories, CAZymes, EC numbers. The output is a text file with one row for each protein and columns for different annotation types.  

See eggnogg-mapper options [here](https://github.com/eggnogdb/eggnog-mapper/wiki/eggNOG-mapper-v2.1.5-to-v2.1.13)

```
#!/bin/bash
#SBATCH --job-name=eggnog
#SBATCH --output=eggnog_%j.log
#SBATCH --error=eggnog_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b


mkdir RRC100_bacteria_eggnogg/

module load eggnog-mapper/2.1.13

emapper.py -i RRC100_bacteria.faa -o RRC100_bacteria --output_dir RRC100_bacteria_eggnogg/

```
The output from eggnogg mapper includes a text file called "RRC100_bacteria.emapper.annotations". This file can be read as a table in R with no modifications.



## Step 7: Use salmon to generate gene counts of each non-redundant bacterial gene in each metagenomic library

```
#!/bin/bash
#SBATCH --job-name=salmon_%j
#SBATCH --output=salmon_%j.log
#SBATCH --error=salmon_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=5gb
#SBATCH --cpus-per-task=36
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

export OMP_NUM_THREADS=36

module load salmon/1.11.4

## Start by indexing the nucleotide fasta file for mapping
salmon index -t /blue/juliemeyer/RRC_metaanalysis/salmon/RRC100_bacteria.fna \
    -i MG_index \
    -k 31

## Next, run the main salmon command in a for loop to quantify all samples
PATH_TO_READS="/blue/juliemeyer/RRC_metaanalysis/noneuk2"

for file in $PATH_TO_READS/*1.fastq.gz
do
        fastq=$(basename $file)
        tail1=_1.fastq.gz
        tail2=_2.fastq.gz
        coral_id=${fastq%$tail1}
        echo "Processing sample ${coral_id}"
        salmon quant --meta -i MG_index --libType A \
                -1 ${PATH_TO_READS}/${coral_id}${tail1} \
                -2 ${PATH_TO_READS}/${coral_id}${tail2} \
                -o ${coral_id}.quant \
                -p 36
done

## INFO ON FLAGS
## -k is length of kmers
## -i is index name
## Salmon quant info:
## --meta changes the salmon quant command to be more specific for metagenomic data rather than transcriptomic data
##  --libType A tells the program to automatically decide the library type 
## -o is the output name
## -p is the nubmer of threads/cpus
```

The salmon output is in a series of subdirectories. Download these subdirectories from hipergator to analyze in R. 

## Step 8: Determine differentially abundant bacterial genes in R
The R code to determine differentially abundant genes using corncob and the salmon counts is in [this repository](https://github.com/meyermicrobiolab/RRC_metaanalysis).





# Other steps outside of data prep for RRC metaanalysis

## Calculate coverage of the non-redundant coassembly across all metagenomic libraries with coverM

I have to do some prep work first because I used the amino acid sequences (.faa) for cd-hit, mmseqs2, and eggnogg-mapper and for mapping reads to get coverage, I will need the nucleotide sequences of just the nonredundant, bacterial genes. From the prodigal output, add the coassembly prefix (ECA, FLK) to each definition line in the nucleotide sequence file of predicted genes (file ending in "pred.fna"). I copied each file and used TextEdit to find and replace (find ">k" and replace with ">ECA_k") for each coassembly. I then used the command line to combine the nucleotide sequences for the two coassemblies as follows:
`cat ECA_OFAV_MG_pred_copy.fna FLK_OFAV_MG_pred_copy.fna > bothcoassemblygenes.fna`

Now I need to reduce the nucleotide sequences down to the subset of only non-redundant, bacterial genes using seqtk again.

```
#!/bin/bash
#SBATCH --job-name=seqtk_%j
#SBATCH --output=seqtk_%j.log
#SBATCH --error=seqtk_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b


module load seqtk

#Extract sequences with names in file name.list, one sequence name per line:
seqtk subseq bothcoassemblygenes.fna bacteria_proteins.txt > RRC100_bacteria.fna
```

I also created lists of the full paths of the forward and reverse reads similar to the lists used for step 2. Below is a snippet of the list as an example.

```
/blue/juliemeyer/RRC_metaanalysis/noneuk2/617_noneuk2_1.fastq.gz
/blue/juliemeyer/RRC_metaanalysis/noneuk2/663_noneuk2_1.fastq.gz
/blue/juliemeyer/RRC_metaanalysis/noneuk2/675_noneuk2_1.fastq.gz
/blue/juliemeyer/RRC_metaanalysis/noneuk2/679_noneuk2_1.fastq.gz
/blue/juliemeyer/RRC_metaanalysis/noneuk2/689_noneuk2_1.fastq.gz
/blue/juliemeyer/RRC_metaanalysis/noneuk2/693_noneuk2_1.fastq.gz
...
```

Now we are ready to start coverM. See [here](https://github.com/wwood/CoverM#usage) for coverM options.

```
#!/bin/bash
#SBATCH --job-name=coverm_%j
#SBATCH --output=coverm_%j.log
#SBATCH --error=coverm_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b


export OMP_NUM_THREADS=5

module load coverm


# Save a file path to the noneuk2 reads needed for mapping
# Base this on the file that contains a list of all the file paths. 
PATH_TO_R1=$(tr '\n' ' ' < /blue/juliemeyer/RRC_metaanalysis/coverM/F_reads.txt)
PATH_TO_R2=$(tr '\n' ' ' < /blue/juliemeyer/RRC_metaanalysis/coverM/R_reads.txt)

# Run coverM to map all noneuk2 reads to the fasta of unique bacterial genes (RRC100_bacteria.fna)
# Generate separate output files for each method

coverm genome -1 ${PATH_TO_R1} -2 ${PATH_TO_R2} \
    --genome-fasta-directory /blue/juliemeyer/RRC_metaanalysis/coverM/ \
    --methods relative_abundance --output-file /blue/juliemeyer/RRC_metaanalysis/coverM/output_relabund.tsv --threads 5


####### PARAMETERS
# -1 is a list of all forward reads, formatted as full paths with a single space between each path
# -2 is a list of all reverse reads, formatted as full paths with a single space between each path
# --genome-fasta-directory provides a directory where fasta file exists
# --methods provides the methods to calculate. Relative_abundance, rpkm, and mean coverage are chosen.
# --output-file is the file to write the abundances to 
# --threads is the number of threads or CPUs to use, where the default is 1 

```


## Annotation of non-redundant bacterial proteins with METABOLIC
See options for METABOLIC [here](https://github.com/AnantharamanLab/METABOLIC/wiki/METABOLIC-Usage#Metabolic_usage)

```
#!/bin/bash
#SBATCH --job-name=metabolic
#SBATCH --output=metab_%j.log
#SBATCH --error=metab_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --mem-per-cpu=100gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b


# input files are .fasta or .faa

module load metabolic/4.0
METABOLIC-G.pl -in /blue/juliemeyer/RRC_metaanalysis/ -o metabolic_G_results 


# if you want metabolic to do the gene-calling with prodigal, the fasta files must end in ".fasta"
# if using unannotated fastas the input option is "-in-gn"; if using protein files the input option is "-in"
```






