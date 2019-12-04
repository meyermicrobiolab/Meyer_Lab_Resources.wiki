## Things I am always trying to figure out how to do:

**I want to create a new dataframe (dis.treat2), keeping only the rows that are "Montastraea cavernosa" in dataframe "dis.treat"**

```R
dis.treat2<-dis.treat[which(dis.treat$Coral=='Montastraea cavernosa'),]
```
OR
```R
dis.treat2<-dis.treat[grepl("Montastraea cavernosa",dis.treat$Coral),]
```


**I want to create a new dataframe (dis.treat3), getting rid of the rows with "Orbicella faveolata"**
```R
dis.treat3<-dis.treat[!grepl("Orbicella faveolata",dis.treat$Coral),]
```




space holder: BUBBLE PLOTS

```R
library(ggplot2)

metadata<-read.table("metadata_binnedgenomes.txt",sep="\t",header=TRUE)
seed<-read.table("seed_functions_morethan10pergenome.txt",sep="\t",header=TRUE,quote="")
seed_meta<-merge(seed,metadata,"metagenome")


##### BUBBLE PLOT
###list from bottom to top for genomes on the y axis
seed_meta$name<-factor(seed_meta$name, levels=c("Guam_bin7_Oceanospirillum","Guam_bin6_Alteromonadales","Guam_bin5_Vibrio","BLZ4_bin7_Rhodospirillales","BLZ4_bin6_Desulfovibrio","BLZ4_bin3_Alteromonadales","LKpool_bin5_Desulfovibrio","Cyano_bin9_Gammaproteobacteria","Cyano_bin1_Alphaproteobacteria","Guam_bin9_Bacteroidetes","Guam_bin8_Bacteroidetes","Guam_bin4_Bacteroidetes","Guam_bin2_Bacteroidetes","Guam_bin1_Bacteroidetes","BLZ4_bin4_Bacteroidetes","LKpool_bin7_Bacteroidetes","LKpool_bin3_Bacteroidetes","LKpool_bin1_Bacteroidetes","Cyano_bin11_Bacteroidetes","Cyano_bin10_Bacteroidetes","Cyano_bin6_Bacteroidetes","Guam_bin12_Roseofilum","BLZD_bin1_Roseofilum","BLZ4_bin2_Roseofilum","LKpool_bin4_Roseofilum","Cyano_bin5_Roseofilum"))

###list from left to right for genomes on the x axis
seed_meta$name<-factor(seed_meta$name, levels=c("Cyano_bin5_Roseofilum","LKpool_bin4_Roseofilum","BLZ4_bin2_Roseofilum","BLZD_bin1_Roseofilum","Guam_bin12_Roseofilum","Cyano_bin6_Bacteroidetes","Cyano_bin10_Bacteroidetes","Cyano_bin11_Bacteroidetes","LKpool_bin1_Bacteroidetes","LKpool_bin3_Bacteroidetes","LKpool_bin7_Bacteroidetes","BLZ4_bin4_Bacteroidetes","Guam_bin1_Bacteroidetes","Guam_bin2_Bacteroidetes","Guam_bin4_Bacteroidetes","Guam_bin8_Bacteroidetes","Guam_bin9_Bacteroidetes","Cyano_bin1_Alphaproteobacteria","Cyano_bin9_Gammaproteobacteria","LKpool_bin5_Desulfovibrio","BLZ4_bin3_Alteromonadales","BLZ4_bin6_Desulfovibrio","BLZ4_bin7_Rhodospirillales","Guam_bin5_Vibrio","Guam_bin6_Alteromonadales","Guam_bin7_Oceanospirillum"))

#Create pdf file placeholders
pdf(file="seed.bubbleplot.pdf",width=8.5)

seed_meta$radius <- sqrt(seed_meta$abundance / pi )
ggplot(seed_meta,aes(name,seed_function,fill=phylum))+
  geom_point(aes(size=radius*2),shape=21)+
  geom_text(aes(label=abundance),size=3)+
  scale_size_identity()+
  theme_bw()+
  theme(axis.text.x=element_text(size=8,angle=90,hjust=1,vjust=0))+
  theme(axis.text.y=element_text(size=8))+
  scale_fill_brewer()

#save to file
dev.off()
```



