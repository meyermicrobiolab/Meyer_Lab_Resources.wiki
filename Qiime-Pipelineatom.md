Commands for this pipeline is based off this [tutorial for power users](https://docs.qiime2.org/2021.4/tutorials/qiime2-for-experienced-microbiome-researchers/) and this [overview workflow](https://docs.qiime2.org/2021.4/tutorials/overview/). I highly suggest going through those webpages if you want a little more background on the steps provided below. QIIME2 uses a unique type of .zip file called an Artifact for analysis. All artifacts have a .qza files extension. We can visualize these artifacts using different function calls that perform analysis on our artifacts to make a visualization with a .qzv file extension. We can view our .qzv files through the [link](view.qiime2.org).

## Step 1: Load Data
The first step is to load our data into QIIME2 to make a QIIME artifact. This is the object that we will be performing our analysis on. You can find more information about loading data [here](https://docs.qiime2.org/2021.4/tutorials/importing/). Because our .fastq files are in phred33V2 format we will need to make a "manifest" file for our reads. The manifest is a .tsv (tab separated) in the format below for all of the samples in your folder. Keep in mind the path to your file must be the absolute path. **You will also have to do this for each folder of files that you have.**
```
sample-id     forward-absolute-filepath     reverse-absolute-filepath
mySample      $PWD/mySample_R1.fastq.gz     $PWD/mySample_R2.fastq.gz
```

Once you have your manifest files we are ready to import our .fastq files into Qiime with this command.

```
qiime tools import \
--type 'SampleData[PairedEndSequencesWithQuality]' \
--input-path manifest.tsv \
--output-path artifact.qza \
--input-format PairedEndFastqManifestPhred33V2
```
We can view our data after importing by using 


## Step 1.5  : Demultiplexing? and Filtering/Trimming?
__*I get a little fuzzy here on my understanding. Since we dont have barcodes in our samples do we need to Demux? I didnt in my walkthrough because in the Rscript you just go straight into filtering and trimming with Dada. Also reading the QIIME [documentation](https://docs.qiime2.org/2021.4/plugins/available/cutadapt/demux-paired/), we dont have a metadata file with the barcode mapped to sample. This makes me think that our samples are already demuxed? These are the [types](https://docs.qiime2.org/2021.4/tutorials/importing/#sequence-data-with-sequence-quality-information-i-e-fastq) for importing if that helps. Qiime2 uses cutadapt for trimming so I used the sequences used in the [Basic Metagenome](https://docs.qiime2.org/2021.4/plugins/available/cutadapt/demux-paired/) tutorial that we have up already. Or have our samples already been cut and run through the above step? When I ran this it didnt say that any of the sequences were cut so this is probably an unnecessary step.*__

```
qiime cutadapt trim-paired \
  --i-demultiplexed-sequences artifact.qza \
  --p-adapter-f AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC \
  --p-adapter-r AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
  --p-error-rate 0.1 \
  --o-trimmed-sequences trimmed-artifact.qza \
  --verbose
```

## Step 2: Denoising the Reads
Most of the DADA2 steps seem to be done with  `qiime dada2 denoise-paired` command. From the [documentation](https://docs.qiime2.org/2021.4/plugins/available/dada2/denoise-paired/) 'This method denoises paired-end sequences, dereplicates them, and filters chimeras'. Our output will be 3 artifacts. The table.qza is your FeatureTable[Frequency], rep-seq.qza is a FeatureTable[Sequence]. These are individual OTU tables for each of our sample folders. This should be done for each of your folders of files. 

 __*I chose 150 to be truncated from the forward and reverse reads because the R command is maxLen=c(150,150). Expected errors are truncated at 2 by default, the same as the R parameter so i didnt include it, but I could just for the verbosity if needed.*__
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
We need to merge our tables together so that we can perform the downstream analysis. In QIIME2 when we merge our Feature-Tables we are not allowed to have duplicate rows so we will have to use the built in `--p-overlap-method`. We can use either `'average', 'error_on_overlapping_feature', 'error_on_overlapping_sample', or 'sum'`.

```
qiime feature-table merge \
  --i-tables table1.qza table2.qza table3.qza (etc.) \
  --p-overlap-method 'average' \
  --o-merged-table all-tables.qza
```
For merging the sequences we don't have to worry about overlapping. 
```
qiime feature-table merge-seqs \
  --i-data req-seqs1.qza rep-seqs.qza rep-seqs3.qza (etc.) \
  --o-merged-table all-seqs.qza
```
Now we are ready to assign taxonomy.
 
## Step 4: Assigning Taxonomy

There are [2 main ways to assign taxonomy](https://docs.qiime2.org/2021.4/tutorials/qiime2-for-experienced-microbiome-researchers/#assigning-taxonomy) in QIIME2, with a reference database, or with a pre-trained classifier. There is already a [SILVAv138 classifier](https://docs.qiime2.org/2021.4/data-resources/) available which is ready to use. This is the only step that I was unable to do through the command line. I had to make a separate bash script. 
_more to come about training a 132 siilva training set to come._
```
qiime feature-classifier classify-sklearn \
  --i-classifier silva-138-99-nb-classifier.qza \
  --i-reads all-seqs.qza \
  --o-classification taxonomy.qza

qiime metadata tabulate \
  --m-input-file taxonomy.qza \
  --o-visualization taxonomy.qzv
```
## Step 5: Robust Aitchison PCA
Now we are ready to make our [Robust Aitchison PCA by using the DEICODE plugin](https://library.qiime2.org/plugins/deicode/19/). This plugin takes a FeatureTable[Frequency], and metadata (optional) and returns a beta diversity ordination file that we can then plot with the [emperor](https://docs.qiime2.org/2021.4/plugins/available/emperor/) plugin.

```
qiime deicode rpca \
--i-table all-tables.qza \
--p-min-feature-count 10 \
--p-min-sample-count 500 \
--o-biplot ordination.qza \
--o-distance-matrix distance.qza

qiime emperor biplot \
    --i-biplot ordination.qza \
    --m-sample-metadata-file sample-metadata.tsv \
    --m-feature-metadata-file taxonomy.qza \
    --o-visualization biplot.qzv \
    --p-number-of-features 8
```
