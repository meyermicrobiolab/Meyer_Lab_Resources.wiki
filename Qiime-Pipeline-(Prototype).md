Commands for this pipeline is based off this [tutorial](https://docs.qiime2.org/2021.4/tutorials/moving-pictures/). 

## Step 1: Load Data
The first step is to load our data into QIIME2 to make a QIIME artifact. This is the object that we will be performing our analysis on. You can find more information about loading data [here](https://docs.qiime2.org/2021.4/tutorials/importing/). Because our .fastq files are in phred33V2 format we will need to make a "manifest" file for our reads. The manifest is a .tsv (tab separated) in the format below for all of the samples in your folder. Keep in mind the path to your file must be the absolute path.
```
sample-id     forward-absolute-filepath     reverse-absolute-filepath
mySample      $PWD/mySample_R1.fastq.gz     $PWD/mySample_R2.fastq.gz
```

Once you have your manifest file we are ready to import our .fastq files into Qiime with this command.

```
qiime tools import \
--type 'SampleData[PairedEndSequencesWithQuality]' \
--input-path manifest.tsv \
--output-path artifact.qza \
--input-format PairedEndFastqManifestPhred33V2
```
We can view our data after importing by using 


## Step 2  : Demultiplexing? and Filtering/Trimming?
This is where I get a little fuzzy on my understanding. Since we dont have barcodes in our samples do we need to Demux? I didnt in my walkthrough because in the Rscript you just go straight into filtering and trimming with Dada. Also reading the QIIME [documentation](https://docs.qiime2.org/2021.4/plugins/available/cutadapt/demux-paired/), we dont have a metadata file with the barcode mapped to sample. This makes me think that our samples are already demuxed? Qiime2 uses cutadapt for trimming so I used the sequences used in the [Basic Metagenome](https://docs.qiime2.org/2021.4/plugins/available/cutadapt/demux-paired/) tutorial that we have up already. Or have our samples already been cut and run through the above step? When I ran this it didnt say that any of the sequences were cut so this is probably an unnecessary step.

```
qiime cutadapt trim-paired \
  --i-demultiplexed-sequences artifact.qza \
  --p-adapter-f AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC \
  --p-adapter-r AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
  --p-error-rate 0.1 \
  --o-trimmed-sequences trimmed-artifact.qza \
  --verbose
```

## Step 2.5: Denoising the Reads
Most of the DADA2 steps seem to be done with  `qiime dada2 denoise-paired` command. From the [documentation](https://docs.qiime2.org/2021.4/plugins/available/dada2/denoise-paired/) 'This method denoises paired-end sequences, dereplicates them, and filters chimeras'. Our output will be 3 artifacts. The table.qza is your FeatureTable[Frequency], rep-seq.qza is a FeatureTable[Sequence]. These are what are our OTU/ASV tables. _ I chose 150 to be truncated from the forward and reverse reads because the R command is maxLen=c(150,150). Expected errors are truncated at 2 by default, the same as the R parameter so i didnt include it, but I could just for the verbosity if needed._
```
qiime dada2 denoise-paired \
  --i-demultiplexed-seqs artifact.qza \
  --p-trunc-len-f 150 \
  --p-trunc-len-r 150 \
  --o-table table.qza \
  --o-representative-sequences rep-seqs.qza \
  --o-denoising-stats denoising-stats.qza
```

## Step 3: Merge Tables
We need to merge our tables together so that we can perform the downstream analysis. this owul dbe like merging the reads together before we make an OTU table in R. However because of the way that QIIME2 makes use of DADA2 we filter for chimeras, denoise, and dereplicate all in the same step. Hwoever in QIIME when we merge our tables we ware not allowed to have duplicate rows. This is where the `--p-overlap-method` comes in. _I chose average but there are other options_ We can use either `'average', 'error_on_overlapping_feature', 'error_on_overlapping_sample', 'sum'  To merge our frequency tables.
```
qiime feature-table merge \
  --i-tables table1.qza table2.qza table3.qza (etc.) \
  --p-overlap-method 'average' \
  --o-merged-table all_tables.qza
```
For merging the sequences we dont have to worry about overlapping. 
```
qiime feature-table merge-seqs \
  --i-data req-seqs1.qza rep-seqs.qza rep-seqs3.qza (etc.) \
  --o-merged-table all_seqs.qza
```

Now we are ready to assign taxonomy. 
## Step 4:Taxonomy

To assign taxonomy to our frequency table we will need to train a classifier type artifact. There is already a [SILVAv138 classifier](https://docs.qiime2.org/2021.4/data-resources/) available which is ready to use.  
_more to come about training a 132 siilva training set to come._
```
qiime feature-classifier classify-sklearn \
  --i-classifier silva-138-99-nb-classifier.qza \
  --i-reads rep-seqs.qza \
  --o-classification taxonomy.qza

qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv
```
## Step 5: Robust Aitchison PCA
Now we are ready to make our [Robust Aitchison PCA by using the DEICODE plugin](https://library.qiime2.org/plugins/deicode/19/). This plugin takes a FeatureTable[Frequency], and metadata (optional) and returns a beta diversity ordination file that we can then plot with the [emperor](https://docs.qiime2.org/2021.4/plugins/available/emperor/) plugin.

```
qiime deicode rpca \
--i-table table.qza \
--p-min-feature-count 10 \
--p-min-sample-count 500 \
--o-biplot ordination.qza \
--o-distance-matrix distance.

qiime emperor biplot \
    --i-biplot ordination.qza \
    --m-sample-metadata-file sample-metadata.tsv \
    --m-feature-metadata-file taxonomy.qza \
    --o-visualization biplot.qzv \
    --p-number-of-features 8
```
