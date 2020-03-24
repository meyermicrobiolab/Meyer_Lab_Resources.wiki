###
The data that we are working with are .csv files where  that have singe entries in every column.
The libraries used are: 
```
library(ggplot2)
library(tidyr)
library(dplyr)
library(plyr)
```
### Read in the first table and format
The first thing we can do is load our starter file and format it.
```
first <- read.csv("VFDB_BAA-450-formatted.csv", h=T,skip=1) #load the table 
first<- first[c(1:4)] #get just the related columns
first <- first[-c(1),] #drop the uneeded row
first<-first[!(first$Related.genes==""),] # get rid of the blank entries in Related.genes
```

### Join the tables together
Now we can create a list of the files that we want to join with our first table, and loop through it to join our tables together easily.
```
files<-dir("csv_files/") #get the list of the .csv filenames
setwd("csv_files/") #enter the directory where your files are located

for (i in 1:length(files)) {      #loop through your file list
  file_in_directory <- read.csv(files[i],h=T, skip=1)   #formatting the data accordingly
  file_in_directory <- file_in_directory[c(1:4)]
  file_in_directory <- file_in_directory[-c(1),]
  first<-join(first, file_in_directory, type="full",match="first")  #and joining the entries together 
}
```

### Absence/Presence Table
Now we can convert this table with all of its entries into a Presence Absence table.
```
setwd("../")#save to main file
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
Using the [gather](https://www.rdocumentation.org/packages/tidyr/versions/0.8.3/topics/gather) function to change our columns into rows cconveritng our data from long to wide.
```
data_long <- gather(first, Prediction, Frequency, 4:15, factor_key=TRUE)
```
### Group the Data
We can look at the [documentation](https://www.rdocumentation.org/packages/dplyr/versions/0.7.8/topics/summarise) for the summarise function to better understand group_by and how that corresponds to our graph.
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
