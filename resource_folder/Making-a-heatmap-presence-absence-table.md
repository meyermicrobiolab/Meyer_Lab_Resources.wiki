### Introduction
This tutorial uses .csv files where the data has an entry for most columns. This is important because we will be joining different tables together based on row commonalities so the more information the better. If you have a completed table you can skip to the 'Make absence Presence Table' or if you have your absence presence table, you can skip to the 'Plot the Bubbleplot' section.
 
### Libraries 
It is important to note that you need to load plyr before dplyr.
```
library(ggplot2)
library(tidyr)
library(plyr)
library(dplyr)
```
### Steps
1. [Read in the tables](#read-in-the-first-table-and-format)
2. [Join the tables](#join-the-tables-together)
3. [Make the absence/presence table](#absence-presence-table)
4. [Convert the Data to long format](#convert-to-long-format)
5. [Group and summarise the data](#group-the-data)
6. [Plot the data](#plot-the-data)

### Read in the first table and format
The first thing we can do is load our starter file and format it to include only the rows or columns that we are interested in. For the data that I used it went something like this:
```
first <- read.csv("VFDB_BAA-450-formatted.csv", h=T,skip=1) #load the table 
first<- first[c(1:4)] #get columns of interest
first <- first[-c(1),] #drop the unneeded row
first<-first[!(first$Related.genes==""),] # get rid of the blank entries in Related.genes
```

### Join the tables together
Now we can create a list of the files that we want to join with our first table, and loop through it to [join](https://www.rdocumentation.org/packages/plyr/versions/1.8.6/topics/join) our tables together easily. We are doing a full join that matches all rows of our "first" table, and then includes the rows of the "file_in_directory" that didn't have a match with our first file, effectively making it so that we get all of our rows in one table. 
```
files<-dir("csv_files/") #get the list of the .csv filenames

for (i in 1:length(files)) {      #loop through your file list
  file_in_directory <- read.csv(paste("csv_files/",files[i],sep=""),h=T, skip=1)   #read in a table
  file_in_directory <- file_in_directory[c(1:4)]  #format it
  file_in_directory <- file_in_directory[-c(1),]
  first<-join(first, file_in_directory, type="full",match="first")  #and joining the entries together 
}
```

### Absence Presence Table
Now we can convert this table with all of its entries into a Presence Absence table pretty easily using [which](http://www.datasciencemadesimple.com/which-function-in-r/) to get the indices of our data that we want to convert. 
```
write.csv(first,"allJoinedRows.csv", row.names = TRUE, na="0") #get rid of NAs and replace them with 0
first <- read.csv("allJoinedRows.csv", h=T, stringsAsFactors = FALSE) #read that table back in
first <- first[-c(1)]   #remove the added column from reimporting
columns <- length(first)  

for(i in 4:columns){ #loop through your colummns 
  s <- which(first[,i] == "-") #get position of the "-"
  first[s,i] <- 0 #replace with 0
  b <- which(first[,i] != 0) #get position of values not 0
  first[b,i] <- 1 #replace with 1
}
write.csv(first,"FrequencyTable.csv", row.names = TRUE) #save the Frequency Table 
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
