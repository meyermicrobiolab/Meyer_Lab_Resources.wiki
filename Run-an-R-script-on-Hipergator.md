If you have >100 samples from your illumina amplicon sequencing run, you will most likely need to run dada2 (to pick ASVs and assign taxonomy) on hipergator instead of your local computer. In addition to a directory with your paired fastq files that have been through cutadapt to remove primers and illumina adaptors, you will need 2 files: **a bash script** and **an r script**.


Example of a bash script (using burst) to run an R script:

```
#!/bin/bash
#SBATCH --job-name=qualityfilter_%j
#SBATCH --output=qualityfilter_%j.log
#SBATCH --error=qualityfilter_%j.err
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user yourname@ufl.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem-per-cpu=60gb
#SBATCH --time=4-00:00:00
#SBATCH --account=juliemeyer
#SBATCH --qos=juliemeyer-b

#
pwd; hostname; date

cd $SLURM_SUBMIT_DIR

module load R

Rscript dada2_hipergator.R
```



You will also need the separate file named in the bash script that contains the R code. An example of the beginning of an R code is shown below. **Don't forget to update the path name for the directory with all of your fastq files**


```
library(dada2) 
library(ggplot2)


path <- "/blue/juliemeyer/yourname/directory_with_cutadapt_fastqs/" #set path to the folder where your sequences are
fns <- list.files(path)
fastqs <- fns[grepl(".fastq$", fns)]
fastqs <- sort(fastqs) # Sort ensures forward/reverse reads are in same order

# Specify the full path to the fnFs and fnRs
fnFs <- sort(list.files(path, pattern="_R1_cut.fastq", full.names = TRUE))
fnRs <- sort(list.files(path, pattern="_R2_cut.fastq", full.names = TRUE))
# Extract sample names, assuming filenames have format: SAMPLENAME_XXX.fastq
sample.names <- sapply(strsplit(basename(fnFs), "_"), `[`, 1)
```




