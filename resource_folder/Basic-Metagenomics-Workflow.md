## Steps
1. [Quality Control](#step-1-is-always-quality-control)
2. [Assembly](#step-2-assembly)
3. [Pull genomes (MAGS) out of assembled metagenomes](#step-3-pull-genomes-out-of-assembled-metagenomes)
4. [Next Steps](#next-steps)

# Step 1 is always Quality Control
We use the "Minoche" filtering method from illumina-utils (https://github.com/merenlab/illumina-utils), followed by cutadapt (https://cutadapt.readthedocs.io/en/stable/) to make sure there are no illumina adaptor sequences on the raw reads (ICBR does NOT remove adaptors). **To begin, create a config file for each of your samples.**

This is an example config file. Change the "project_name" to your sample name and replace email and full path as appropriate for your data. When sequencing on the NextSeq, you will get 4 R1 reads and 4 R2 reads for each sample, simply list them all in the config file. The output of quality-filtered reads will be just a single R1 and a single R2 for the sample. Repeat for each metagenome library.
```
[general]
project_name = McAH
researcher_email = juliemeyer@ufl.edu
input_directory = /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/
output_directory = /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/

[files]
pair_1 = McAH_S14_L001_R1_001.fastq.gz, McAH_S14_L002_R1_001.fastq.gz, McAH_S14_L003_R1_001.fastq.gz, McAH_S14_L004_R1_001.fastq.gz
pair_2 = McAH_S14_L001_R2_001.fastq.gz, McAH_S14_L002_R2_001.fastq.gz, McAH_S14_L003_R2_001.fastq.gz, McAH_S14_L004_R2_001.fastq.gz
```


## Sample script with minoche filtering, followed by cutadapt.
The memory per cpu in this example is the maximum values for our research subscription. If you need more memory, you have the option to submit a script with "burst" (basically a low-priority, but high memory scheduler). See UFRC page here: https://help.rc.ufl.edu/doc/Account_and_QOS_limits_under_SLURM for more details. Also note that I collect qc data on the raw reads at the beginning, on minoche filtered reads in the middle (minoche filtering will give a stats reports automatically), and on cutadapt processed reads at the end. Cutadapt, as used here, only trims adaptors off of the reads, so the read count won't change. (To see how many reads were trimmed with cutadapt, the data will be reported in the job's .err file.) Best practice is to keep all of this qc data, as you should be reporting, at a minimum, how many reads went into your assemblies.

```
#!/bin/bash
#SBATCH --job-name=metag_%j
#SBATCH --output=metag_%j.log
#SBATCH --error=metag_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=120:00:00

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR

module load fastqc
#fastqc *.fastq.gz

### create config files for each library

module load gcc/5.2.0 illumina-utils/2.3
iu-filter-quality-minoche --visualize-quality-curves config_iu_McAH.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McAI.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McBH.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McBI.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McD1.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McD2.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McD3.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McD4.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McEH.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McEI.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McGH.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McGNI.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McLGH.txt
iu-filter-quality-minoche --visualize-quality-curves config_iu_McLGI.txt

module load cutadapt
files_cut=`ls | grep "QUALITY_PASSED_R1.fastq.gz"`

for R1 in $files_cut
do
	R1_cut=`echo $R1 | cut -d R -f1`R1_cut.fastq.gz
	R2=`echo $R1 | cut -d R -f1`R2.fastq.gz
	R2_cut=`echo $R1 | cut -d R -f1`R2_cut.fastq.gz
	cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT -o $R1_cut -p $R2_cut $R1 $R2
done

module load fastqc
fastqc *cut.fastq.gz
```

# Step 2 Assembly
My current favorite assembler is megahit, but I have also used IDBA-UD and metaSPAdes. Here is an example script for megahit. A decent sized metagenome sequencing reads (ex. ~3GB each for R1 and R2 quality-filtered and cutadapt processed fastq files or ~40 million reads) will probably take a few days to assemble. Follow the assembly with "quast" to get an idea of how well the assembly worked. You are looking for fewer, longer contigs rather than tons of little contigs (< 5Kbp). A good metagenome assembly will have the longest contig in the hundreds of thousands of basepairs. 

## Sample script for assembly, followed by quast.

```
#!/bin/bash
#SBATCH --job-name=metag_%j
#SBATCH --output=metag_%j.log
#SBATCH --error=metag_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=31-00:00:00

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR

module load megahit
module load quast

megahit -1 McAH-QUALITY_PASSED_R1_cut.fastq.gz -2 McAH-QUALITY_PASSED_R2_cut.fastq.gz -o McAH_megahit_out/ --min-contig-len 1000
quast.py -o quast_McAH_Megahit McAH_megahit_out/final.contigs.fa
```

Really large metagenome libraries (ex. 95 million reads, > 7GB fastq files) may fail to assemble---for these, you need to break it up into smaller assemblies and then merge the assemblies. You may also want to merge assemblies depending on the structure of your project. Note, you may not need to do any merging of assemblies. (**FYI, word on the street is that merged assemblies are not useful for binning MAGs**). The first step for merging assemblies will be to concatenate all of the fasta files from the different assemblies. However, each contig in the merged file must have a unique identifier. For example, the definition lines (the line that starts with ">", aka the "carrot") of sequences from a Megahit assembly might look like this: 
```
>k141_13 flag=1 multi=100.0000 len=1013

```
But you have done 15 metagenome assemblies with megahit and it is certain that there is another contig that is named k141_13 and there is a chance that it happens to also be the same length and the definition lines would be identical. Minimus cannot deal with duplicated contig names (and why should it?). If you used a script to simplify the definition lines before merging (using binsanity or anvi'o) you would definitely end up with duplicate contig names. 

_IN DEVELOPMENT Here is a small script you can run from the command line on a folder of fastas to create unique definition lines from a bunch of assemblies._

## OPTIONAL - Sample script for merging assemblies.

```
#!/bin/bash
#SBATCH --job-name=minimus_%j
#SBATCH --output=minimus_%j.log
#SBATCH --error=minimus_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=31-00:00:00

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR

# combine assemblies by seagrass species
cat S*_final.contigs.fa > Syringodium_primary_contigs.fasta

# remove contigs that have complete overlaps
module load cdhit
cd-hit-est -i Syringodium_primary_contigs.fasta -o Syringodium_primary_contigs.99.fasta -T 90 -M 500000 -c 0.99 -n 10

# simplify the definition lines of the fasta file
module load binsanity
simplify-fasta -i /ufrc/juliemeyer/juliemeyer/SEAGRASS_METAGENOMES_NS1460/Syringodium_primary_contigs.99.fasta -o /ufrc/juliemeyer/juliemeyer/SEAGRASS_METAGENOMES_NS1460/Syringodium_primary_simple.fasta

# merging assemblies with minimus2
module load amos
toAmos -s Syringodium_primary_simple.fasta -o Syringodium_primary_simple.afg

minimus2 Syringodium_primary_simple -D OVERLAP=100 MINID=95

cat Syringodium_primary_simple.fasta Syringodium_primary_simple.singletons.seq > Syringodium_secondary_contigs.fasta

# assess quality of merged assembly
module load quast
quast.py -o quast_Syringodium_secondary_contigs Syringodium_secondary_contigs.fasta
```

# Step 3 Pull genomes out of assembled metagenomes
There are many ways to analyze metagenomic data, but the most likely first thing you will want to do with the assemblies is pull out MAGs. This will complement analysis of assembled metagenomes. Hopefully you will get a few high quality MAGs for each metagenome, from the most dominant organisms in your sample.

### Sample script for using MetaBAT to bin MAGs from metagenomes.
(FYI, I tried binsanity extensively and it takes a much longer time than metabat, with more confusing output). So, for now my favorite binner is MetaBAT. The first step will be to simplify the definition line of the fasta file containing the assembled metagenome **before the mapping** - the mapping may be used for several downstream analyses, including anvi'o, so **keep the sorted bam file**.

If you are using **IMG annotated fastas** for mapping, you can simplify the definition lines with this simple sed command in place of the binsanity simplify-fasta command in the script below (THUS preserving the IMG contig numbers for future reference). Here, I am fixing the definition lines of the fasta nucleic acid (fna) file from the IMG download to a more informative name (to me) ending with .fa (which is needed for anvi'o). **Do this for each fasta file:**

### SED one-liner to change definition lines of IMG annotated fastas
```
sed 's/>.*: />/g' 2574179787.fna > E_2574179787.fa
```

Then, you are mapping the reads to the assembled metagenome so that MetaBAT will have coverage data to help parse out MAGs. Additional information on MetaBAT here: https://bitbucket.org/berkeleylab/metabat/wiki/Best%20Binning%20Practices

```
#!/bin/bash
#SBATCH --job-name=map_bin_%j
#SBATCH --output=map_bin_%j.log
#SBATCH --error=map_bin_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=31-00:00:00

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR


###### REQUIRES CONTIG FILE (your assembled metagenome in fasta file) WITH SIMPLE DEF LINES
###### You can simplify definition lines from the MegaHit assembly with binsanity as below or from IMG fastas using the sed one-liner in the wiki

module load binsanity
simplify-fasta -i /ufrc/juliemeyer/juliemeyer/SEAGRASS_METAGENOMES_NS1460/Halodule/HH0818_megahit_out/HH0818_final.contigs.fa -o /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/Halodule/HH0818_simple.fasta
module unload binsanity
# will get perl error if not unloaded

module load bowtie2
mkdir HH0818_map/
cd HH0818_map/
bowtie2-build -f ../HH0818_simple.fasta map_HH0818
bowtie2 -q --phred33 -x map_HH0818 -1 ../HH0818-QUALITY_PASSED_R1_cut.fastq.gz -2 ../HH0818-QUALITY_PASSED_R2_cut.fastq.gz -S map_HH0818.sam

module load samtools
samtools view -bS -o map_HH0818.bam map_HH0818.sam
samtools sort map_HH0818.bam -o map_HH0818_sort.bam
samtools index map_HH0818_sort.bam

cd ../

module load metabat/2.13
jgi_summarize_bam_contig_depths --outputDepth HH0818_depth.txt /ufrc/juliemeyer/juliemeyer/SEAGRASS_METAGENOMES_NS1460/Halodule/HH0818_map/*sort.bam

metabat2 -i HH0818_final.contigs.fa -o metabat_HH0818 -a HH0818_depth.txt -t 24

mkdir metabat_HH0818_fastas
mv metabat*fa metabat_HH0818_fastas
cd metabat_HH0818_fastas

module load checkm
checkm lineage_wf -t 8 -x fa /ufrc/juliemeyer/juliemeyer/SEAGRASS_METAGENOMES_NS1460/Halodule/metabat_HH0818_fastas/ /ufrc/juliemeyer/juliemeyer/SEAGRASS_METAGENOMES_NS1460/Halodule/metabat_HH0818_fastas/checkm/
```

*Keep the sorted bam file from the mapping. You will also have a directory of the fasta file for each MAG (bin). The checkm summary will tell you the broad taxonomy of each MAG, plus the completeness and contamination of the genome (a population genome). The map_bin_[jobid].log is the summary of the checkm process, I copy this file into something more meaningful. This works from the command line, but doesn't seem to work within the script.

```
cp map_bin_*.log HH0818_checkm.txt
```
## Now what do I do with my MAGs?
A very useful resource for confirming the quality and taxonomy of the MAGs beyond what checkm tells you is the MiGA Online tool. Create a free account to save your results. [http://enve-omics.ce.gatech.edu:3000/](MiGA)


# Next steps
What you do from this point will depend on the goals of your project. First, I like to assess how good the sequencing was with **nonpareil**. This gives an estimate of the coverage of your sequencing effort by a rarefaction analysis of your metagenome reads. In other words, did I sequence enough to capture the diversity present in my library sample? Submit the quality controlled R1 fastq.gz file to the online portal along with your email address and an informative job name here: http://enve-omics.ce.gatech.edu/nonpareil/
I save the coverage graph by right-clicking it and report the coverage estimate as part of my metagenome stats.

Next, you will likely want to annotate the assembled metagenomes and/or MAGs. I prefer to do this through **IMG/MER** (https://img.jgi.doe.gov/cgi-bin/mer/main.cgi) where I can keep my data private (and shareable within our group) for up to 2 years, but can also easily compare to publicly available genomes and metagenomes with a convenient web interface. Sign up for a free account with your UF email and you are good to go. You can also annotate metagenomes with **MG-RAST** or genomes/MAGs with **RAST**. I personally don't find MG-RAST very user-friendly or sophisticated, but it can be convenient for a fast, quick-and-dirty look at the data. I like RAST annotations for genomes/MAGs because you can get a hierarchical functional classification that is easy to compare across groups/organisms. For example, while individual genes may not be shared across genomes, maybe the functions are still shared, but accomplished by different genes. Having that hierarchy allows me to look at the broader functions, not just specific genes. Lastly, you can always also annotate metagenomes or genomes via command line (and it is part of a typical anvio workflow) using Prokka.

**Anvio** is a visualization tool that can be used for looking at both metagenomes or genomes. It can be used for an alternative binning method of metagenomes (or a way to look at bins you've generated in other programs). (I haven't used it this way yet, so I don't have much to say on it). See the anvio tutorial on metagenomes here: http://merenlab.org/2016/06/22/anvio-tutorial-v2/

You may also want to do comparative genomics of MAGs and/or whole genomes ("pangenome" type analysis), which is well-facilitated by anvio. An example of this is my BBD metagenomes paper (https://www.frontiersin.org/articles/10.3389/fmicb.2017.00618/full). See the anvio tutorial on pangenome analyis: http://merenlab.org/2016/11/08/pangenomics-v2/

You might want to know the abundance of specific otus in a metagenomic dataset using the quality controlled reads (rather than the assembled metagenome which has lost the abundance data), see **[singleM](https://github.com/wwood/singlem)** OR you want to know the phylogenetic makeup of your assembled metagenome, see **[graftM](https://github.com/geronimp/graftM)**. 

### Sample script for graftM
Here I want to see the phylogenetic makeup of the reads (here just R1) from 15 metagenome libraries:
```
module load graftm
graftM graft --forward McAH-QUALITY_PASSED_R1_cut.fastq.gz McAI-QUALITY_PASSED_R1_cut.fastq.gz McBH-QUALITY_PASSED_R1_cut.fastq.gz McBI-QUALITY_PASSED_R1_cut.fastq.gz McD1-QUALITY_PASSED_R1_cut.fastq.gz McD2-QUALITY_PASSED_R1_cut.fastq.gz McD3-QUALITY_PASSED_R1_cut.fastq.gz McD4-QUALITY_PASSED_R1_cut.fastq.gz McD6-QUALITY_PASSED_R1_cut.fastq.gz McEH-QUALITY_PASSED_R1_cut.fastq.gz McEI-QUALITY_PASSED_R1_cut.fastq.gz McGH-QUALITY_PASSED_R1_cut.fastq.gz McGNI-QUALITY_PASSED_R1_cut.fastq.gz McLGH-QUALITY_PASSED_R1_cut.fastq.gz McLGI-QUALITY_PASSED_R1_cut.fastq.gz --output_directory graftM_SCTLD --graftm_package /ufrc/data/reference/graftm/7/7.07.ribosomal_protein_L2_rplB.gpkg
```
You could also choose other gene databases, like nifH. Look around in the /ufrc/data/reference/graftm/7/ directory for the other options.

This list is not meant to be exhaustive, just to give ideas of where to start. I encourage lab members to add more ideas/tools that they find useful.

### Some typical kinds of figures in metagenomics papers:
**Heatmaps** showing relative abundance of functions in metagenomes, separated by samples or by taxonomy; probably a very overused visualization, but it is a convenient way to show a lot of data in a small space. Download annotation data from IMG/MER and/or RAST and use R to organize, visualize, do stats, and plot heatmaps. 

**Bubble plots** are an alternative to heatmaps, where bubble size correlates with abundance and bubbles can be colored by sample type, taxonomy, etc. Again, use R for preparing/analyzing/plotting data.

**Phylogenetic trees** of particular genes of interest: pull out the full-length genes from your annotated metagenomes or MAGs, along with sequences from other groups for comparison. I use the free software **MEGA** (https://www.megasoftware.net/) to align sequences and to make trees from either nucleic acid sequences or amino acid sequences.

**Gene neighborhoods/Gene Synteny**: For functions achieved by gene clusters, how conserved are the operons across species? I haven't made this type of figure for several years, so I'm not sure the best program/method for generating this figure. For an example, see Figure 5 in this recent paper: https://rdcu.be/bDJnU

**GToTree**: A new tool for "phylogenomics" ---Basically building phylogenetic trees from whole genomes/MAGs. I have not played around with this yet, but looks like a very promising tool using a lot of files you may have already generated in the course of binning and anvi'o. [Github repository](https://github.com/AstrobioMike/GToTree/wiki/what-is-gtotree%3F) and [paper](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btz188/5378708) on GToTree.
