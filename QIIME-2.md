The purpose of this tutorial is to show how to use QIIME 2 to perform ANCOM analysis on files generated through when following the DADA2 pipeline in R. Specifically using an OTU table, a Taxon table, and a metadata file. Almost all of the work done, I suggest doing on the hiper-gator.

1. Format the data

One of the first things that we want to do is format the files by removing any quotes and adding headers. You can add the headers using any text editor but I prefer to use `vi _textfile.txt_` or `vim _textfiile.txt_` from the command line for efficiency. Starting with the OTU table, we need to add the header in the first column. Opening the file press the _i_ key on your keyboard to open up the insert mode and type _sample-id_ in-between the first set of empty quotes. When you're done making your changes press the _esc_ key to exit the insert mode and then press _:wq_ to save and exit. The w writes to the file and the q is for exiting the file. Repeat this step with the metadata.txt file, making sure that the column headers for the OTU, Taxon, and metadata files **MATCH**. Now we need to remove the quotes from the OTU, and Taxon Tables with `sed`.
```
sed -i 's/\"//g' 
```