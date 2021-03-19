# Steps
1. [Quality Control](#Step-1-is-always-Quality-Control)
2. [Assembly](#step-2-assembly)
3. [Assess Genome Quality](#step-3-assess-genome-quality)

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



# Step 3 Assess Genome Quality




