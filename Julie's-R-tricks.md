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
