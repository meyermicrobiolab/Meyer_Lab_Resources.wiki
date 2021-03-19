# Prep work that we will do together during Genome Assembly Party March 2021
* Learn how to open terminal and file transfer protocol; Connect to hipergator; [additional details on HiPerGator Cheat Sheet](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/wiki/HiPerGator-Cheat-Sheet)
* Learn about research computing subscription and SLURM: Subscription, BURST, Development Node
* Move your pair of sequencing reads to your own directory
* Open up a dev node session and run fastqc 
* Download and examine fastqc results
* Open a text editor and write config file and script.
* Upload script to hipergator and submit job
* Learn how to check status of jobs

# Steps for Genome Assembly
1. [Quality Control](#step-1-is-always-quality-control)
2. [Assembly](#step-2-assembly)
3. [Assess Genome Quality](#step-3-assess-genome-quality)

# Step 1 is always Quality Control
We use the "Minoche" filtering method from illumina-utils (https://github.com/merenlab/illumina-utils), followed by cutadapt (https://cutadapt.readthedocs.io/en/stable/) to make sure there are no illumina adaptor sequences on the raw reads (ICBR does NOT remove adaptors). **To begin, create a config file for each of your samples.**

This is an example config file. Change the "project_name" to your sample name and replace email and full path as appropriate for your data. When sequencing on the NextSeq, you will get 4 R1 reads and 4 R2 reads for each sample, simply list them all in the config file. The output of quality-filtered reads will be just a single R1 and a single R2 for the sample. Repeat for each metagenome library.
```
[general]
project_name = MM17-34
researcher_email = juliemeyer@ufl.edu
input_directory = /blue/juliemeyer/share/March2021_genome_assembly_party/
output_directory = /blue/juliemeyer/share/March2021_genome_assembly_party/

[files]
pair_1 = MM17-34_S10_L001_R1_001.fastq.gz
pair_2 = MM17-34_S10_L001_R2_001.fastq.gz
```

## Sample script with minoche filtering, followed by cutadapt.

```
#!/bin/bash
#SBATCH --job-name=QC_%j
#SBATCH --output=QC_%j.log
#SBATCH --error=QC_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem-per-cpu=50gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

pwd; hostname; date

module load fastqc
#fastqc *.fastq.gz

### create config files for each library

module load gcc/5.2.0 illumina-utils/2.3
iu-filter-quality-minoche --visualize-quality-curves config_iu_MM17-34.txt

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

```
#!/bin/bash
#SBATCH --job-name=assemble_%j
#SBATCH --output=assemble_%j.log
#SBATCH --error=assemble_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=juliemeyer@ufl.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem-per-cpu=50gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

pwd; hostname; date

module load spades
module load quast

spades.py --isolate -1 MM17-34-QUALITY_PASSED_R1_cut.fastq.gz -2 MM17-34-QUALITY_PASSED_R2_cut.fastq.gz -o MM17_34_assembly/
```


# Step 3 Assess Genome Quality




