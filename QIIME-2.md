
## Intro
The purpose of this tutorial is to show how to use QIIME 2 to perform ANCOM analysis on files generated through when following the DADA2 pipeline in R. Specifically using an OTU table, a Taxon table, and a metadata file. Almost all of the work done, I suggest doing on the hiper-gator.

## Steps
1. Format the Data
2. Convert OTU to BIOM file
3. Import into QIIME2
4. Run ANCOM
5. Join with Taxon Table 

##  Format the data

One of the first things that we want to do is format the files by removing any quotes and adding headers. You can add the headers using any text editor but I prefer to use `vi _textfile.txt_` or `vim _textfile.txt_` from the command line for efficiency. Starting with the OTU table, we need to add the header in the first column. Opening the file press the _i_ key on your keyboard to open up the insert mode and type _sample-id_ in-between the first set of empty quotes. When you're done making your changes press the _esc_ key to exit the insert mode and then press _:wq_ to save and exit. The w writes to the file and the q is for exiting the file. Repeat this step with the metadata.txt file, making sure that the column headers for the OTU, Taxon, and metadata files **MATCH**. Now we need to remove the quotes from the OTU, and Taxon Tables with `sed`.
```
     sed -i 's/\"//g' __yourfile.txt__
```
Repeat for the Taxon Table.

## Create a BIOM File from the OTU Table

Since we are doing this in the Hiper-Gator we can simply load the BIOM module to accomplish this task
```
module load biom
biom convert -i table.txt -o table.from_txt_hdf5.biom --table-type="OTU table" --to-hdf5
```

## Load into QIIME
Before we load the QIIME2 module we need to **REMOVE THE BIOM AND PYTHON MODULES** otherwise we will get some strange error messages. 
```
module list ##This shows what modules you have loaded
module unload python
module unload biom
module load qiime2
```

qiime tools import \
--input-path yourfile.biom \
--type 'FeatureTable[Frequency]' \
--source-format BIOMV210Format \
--output-path your-feature-table.qza

## 


