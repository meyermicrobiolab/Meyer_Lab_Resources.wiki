## Generate Distinct Colors

### Qualitative Color Palette with RColorBrewer
``` R
library(RColorBrewer)
qual_col_paths = brewer.pal.info[brewer.pal.info$category=='qual',]
palette<-unlist(mapply(brewer.pal, palette$maxcolors, rownames(qual_col_pals)))
```
Makes a palette with all of RColorBrewers qualitative color palettes combined
### Colorblind friendly palettes
`my20colors<-c("#c26162","#d689c2","#d64142","#6db643","#9c58cb","#cdab39","#626fdf","#5cba78","#bd3fa0","#497535","#de76dd","#949345","#6e58a2","#cd6529","#46aed7","#d94681","#49b39c","#9e4e77","#bd814c","#798fd5")`

`my50colors<-c("#e48ab2","#54c44e","#9e40b6","#a8be30","#9162db","#429a38","#db70db","#85bb4e","#5365d5","#ceb535","#618ae9","#e9a034","#7553a1","#39c685","#b53492","#7ac283","#df3e7d","#58bea1","#c83046","#43ccd7","#dc4e2e","#56a6d9","#e17b31","#446ba9","#b6851a","#c99ae7","#a9a93e","#dc62aa","#487229","#b878be","#778526","#9292d5","#a9471c","#2da0a1","#de6161","#2d7a55","#a64364","#5c9a5b","#985382","#a5b069","#9f4d45","#d0aa5c","#e18387","#70692c","#f08c68","#9b7a2d","#c0745a","#dba577","#8c5c2e","#bc7335") `

`my70colors<-c(my20colors, my50colors)`

`my70colors.v2<-rev(my70colors)`