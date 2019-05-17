# Step 1 is always Quality Control
We use the "Minoche" filtering method from illumina-utils (https://github.com/merenlab/illumina-utils), followed by cutadapt (https://cutadapt.readthedocs.io/en/stable/) to make sure there are no illumina adaptor sequences on the raw reads (ICBR does NOT remove adaptors). **To begin, create a config file for each of your samples.**

This is an example config file. Change the "project_name" to your sample name and replace email and full path as appropriate for your data. When sequencing on the NextSeq, you will get 4 R1 reads and 4 R2 reads for each sample, simply list them all in the config file. The output of quality-filtered reads will be just a single R1 and a single R2 for the sample. Repeat for each metagenome library.
```[general]
project_name = McAH
researcher_email = juliemeyer@ufl.edu
input_directory = /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/
output_directory = /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/

[files]
pair_1 = McAH_S14_L001_R1_001.fastq.gz, McAH_S14_L002_R1_001.fastq.gz, McAH_S14_L003_R1_001.fastq.gz, McAH_S14_L004_R1_001.fastq.gz
pair_2 = McAH_S14_L001_R2_001.fastq.gz, McAH_S14_L002_R2_001.fastq.gz, McAH_S14_L003_R2_001.fastq.gz, McAH_S14_L004_R2_001.fastq.gz
```


## Sample script with minoche filtering, followed by cutadapt.
The memory per cpu and the wall time in this example are the maximum values for our research subscription. If you need more memory, you have the option to submit a script with "burst" (basically a low-priority, but high memory scheduler). See UFRC page here: https://help.rc.ufl.edu/doc/Account_and_QOS_limits_under_SLURM for more details. Also note that I collect qc data on the raw reads at the beginning, on minoche filtered reads in the middle (minoche filtering will give a stats reports automatically), and on cutadapt processed reads at the end. Cutadapt, as used here, only trims adaptors off of the reads, so the read count won't change. (To see how many reads were trimmed with cutadapt, the data will be reported in the job's .err file.) Best practice is to keep all of this qc data, as you should be reporting, at a minimum, how many reads went into your assemblies.

```#!/bin/bash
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
My current favorite assembler is megahit, but I have also used IDBA and metaSPAdes. Here is an example script for megahit. A decent sized metagenome sequencing reads (ex. ~3GB each for R1 and R2 quality-filtered and cutadapt processed fastq files or ~40 million reads) will probably take a few days to assemble, so write separate scripts for each metagenome library (you will timeout if you put all the assemblies in one script). Follow the assembly with "quast" to get an idea of how well the assembly worked. You are looking for fewer, longer contigs rather than tons of little contigs (< 5Kbp). A good metagenome assembly will have the longest contig in the hundreds of thousands of basepairs. 

## Sample script for assembly, followed by quast.

```#!/bin/bash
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

module load megahit
module load quast

megahit -1 McAH-QUALITY_PASSED_R1_cut.fastq.gz -2 McAH-QUALITY_PASSED_R2_cut.fastq.gz -o McAH_megahit_out/ --min-contig-len 1000
quast.py -o quast_McAH_Megahit McAH_megahit_out/final.contigs.fa
```

Really large metagenome libraries (ex. 95 million reads, > 7GB fastq files) may fail to assemble---for these, you need to break it up into smaller assemblies and then merge the assemblies. You may also want to merge assemblies depending on the structure of your project, in order to get the best Metagenome-Assembled Genomes (MAGs) possible. The first step will be to concatenate all of the fasta files from the different assemblies.

## Sample script for merging assemblies.

```#!/bin/bash
#SBATCH --job-name=minimus_%j
#SBATCH --output=minimus_%j.log
#SBATCH --error=minimus_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=120:00:00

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

# Step 3 Pull genomes (MAGs) out of assembled metagenomes
There are many ways to analyze metagenomic data, but the most likely first thing you will want to do with the assemblies is pull out MAGs. This will complement analysis of assembled metagenomes. Hopefully you will get a few high quality MAGs for each metagenome, from the most dominant organisms in your sample.

### Sample script for using binsanity to bin MAGs from metagenomes.
The first step will be to simplify the definition line of the fasta file containing the assembled metagenome. If you are using a merged assembly, you can skip this step because you already had to do that before the merge. Note that binsanity requires full paths for file locations. You are doing a mapping of the reads to the assembled metagenome so that binsanity will have coverage data to help parse out MAGs. Additional information on binsanity here: https://github.com/edgraham/BinSanity/wiki

```#!/bin/bash
#SBATCH --job-name=map_binsanity_%j
#SBATCH --output=map_binsanity_%j.log
#SBATCH --error=map_binsanity_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user juliemeyer@ufl.edu
#SBATCH --nodes 1
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=120:00:00

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR

module load binsanity
###### REQUIRES CONTIG FILE WITH SIMPLE DEF LINES
simplify-fasta -i /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/McAH_megahit_out/final.contigs.fa -o /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/McAH_simple.fasta

module load bowtie2
mkdir McAH_map/
cd McAH_map/
bowtie2-build -f ../McAH_simple.fasta map_McAH
bowtie2 -q --phred33 -x map_McAH -1 ../McAH-QUALITY_PASSED_R1_cut.fastq.gz -2 ../McAH-QUALITY_PASSED_R2_cut.fastq.gz -S map_McAH.sam

module load samtools
samtools view -bS -o map_McAH.bam map_McAH.sam
samtools sort map_McAH.bam -o map_McAH_sort.bam
samtools index map_McAH_sort.bam

cd../

get-ids -f /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/ -l McAH_simple.fasta -o ids_McAH.txt
Binsanity-profile -i McAH_simple.fasta -s McAH_map/ --ids ids_McAH.txt -c McAH
Binsanity-wf -f /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/ -l McAH_simple.fasta -c McAH.cov.x100.lognorm
```


