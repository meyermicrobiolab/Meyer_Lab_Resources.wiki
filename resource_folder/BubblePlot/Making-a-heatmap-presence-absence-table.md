## Introduction
This tutorial uses data that has been split already into presence/absence tables of the predicted gene (there will be multiple), a single key text file that includes the VFClass and Virulence Factor of the genes, and a single metadata text file. For example one of the presence/absence tables

##### VFDB_BAA-450.txt
![](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/blob/master/images/bubbleplot_example_data.PNG)

##### VFDB_key.txt
![](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/blob/master/images/bubbleplot_key.PNG)

##### vibrio_metadata.txt
![](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/blob/master/images/bubbleplot_metadata.PNG)


## Libraries
```
library(ggplot2)
library(dplyr)
library(reshape2)
```

## Read in your tables

```
key<-read.table("VFDB_key.txt",sep="\t",header=T)
vibrio_meta<-read.table("vibrio_metadata.txt",sep="\t",header=TRUE)

a<-read.table("VFDB_BAA-450.txt",sep="\t",header=T)
b<-read.table("VFDB_MCA25.txt",sep="\t",header=T)
c<-read.table("VFDB_MCA32.txt",sep="\t",header=T)
d<-read.table("VFDB_McD22-P3.txt",sep="\t",header=T)
e<-read.table("VFDB_OCN008.txt",sep="\t",header=T)
```

### Merge the tables together 
merge teh tables together and then transform the data into a long format
```
#Repeat this pattern for all your tables
aa<-merge(a,b,"Gene", all=TRUE)
ab<-merge(aa,c,"Gene", all=TRUE)
ac<-merge(ab,d,"Gene", all=TRUE)
ad<-merge(ac,e,"Gene", all=TRUE)
ae<-merge(ad,f,"Gene", all=TRUE)

#after all tables merged
ak[is.na(ak)] <- 0
ak_long<-melt(ak,id.vars="Gene",variable.name="Sample",value.name="Count")
keyed<-merge(key,ak_long,"Gene",all=TRUE)

```

### Convert to long format
Using the [gather](https://www.rdocumentation.org/packages/tidyr/versions/0.8.3/topics/gather) function to change our columns into rows converting our data from [long to wide](http://www.cookbook-r.com/Manipulating_data/Converting_data_between_wide_and_long_format/).
```
data_long <- gather(first, Prediction, Frequency, 4:15, factor_key=TRUE)
```
### Group the Data
We can look at the documentation for the [summarise](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8/topics/summarise) function to better understand group_by and how that corresponds to our graph.
```
grouped_data <- data_long %>% #group the data by VFClass and Prediciton
  group_by(VFclass,Prediction)

#summarise the data to include the frequency as the count of the Frequencies per VFclass
grouped_summary<-dplyr::summarise(grouped_data, Frequency = n())
```

### Plot the Data
Plot the summary
```
ggplot(grouped_summary,aes(Prediction, VFclass,size=Frequency))+
  geom_point(shape=21, show.legend=TRUE)+
  theme_bw()+
  theme(axis.text.x=element_text(size=8,angle=90,hjust=1,vjust=0))+
  theme(axis.text.y=element_text(size=8))+
  scale_fill_brewer()
```
