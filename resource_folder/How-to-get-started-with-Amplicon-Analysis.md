Using the tools tab in RStudio, open the "Install packages" option. When the new window opens, make sure "Install dependencies" is checked (this will install additional packages required to run the specific package being installed). 
Type "devtools" into the "Package" blank and click "Install." devtools will allow you to install:
* Aldex2 
* CoDaSeq

devtools allows packages to be pulled from the github:

```R
devtools::install_github("ggloor/ALDEx_bioc")
```
```R
devtools::install_github('ggloor/CoDaSeq/CoDaSeq')
```

Type "BiocManager" into the "Package" blank and click "Install." BiocManager will allow you to install: 
* dada2 
* phyloseq

```R
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("dada2")
```
```R
if(!requireNamespace("BiocManager")){
  install.packages("BiocManager")
}
BiocManager::install("phyloseq")
```

