# Differential Abundance

Differential abundance tests are common analyses we employ to identify microbial taxa or genes that are enriched or depleted with a given condition (ex - reef, oxygen level, coral species). There are many options when it comes to differential abundance tests, so it can be challenging to know which test to use. This page serves as a resource for different tests our lab has used in the past. Existing research on differential abundance tests comparing many tools can provide some direction on which tool to use. For a good example, see [Nearing et al. 2022](https://www.nature.com/articles/s41467-022-28034-z). Specifically, their [table 1](https://www.nature.com/articles/s41467-022-28034-z/tables/1) includes an overview of the different tools they tested.    

Our lab members have used the following tools: Corncob, DESeq2, and ALDEx2. We have also tried ANCOM-BC (or ANCOM-II?), but struggled to get the tool to work. Under each tool, we will provide example code and pros/cons of the tool.   

**Contents**
* [Corncob](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/wiki/Differential-Abundance-%E2%80%90-Options-and-Code#corncob)
* DESeq2
* ALDEx2

## Corncob

Corncob is a great tool for differential abundance. Some of the positive aspects of Corncob:      
* built for microbiome-based research (16S, whole genome sequencing (WGS))
* works on a phyloseq object with raw counts making it relatively easy to use
* works with BOTH continuous or categorical variables
* can test both abundance and variance, so you could also ask "is the variance in taxon x changing across a given covariate?"     

Some negative to neutral aspects of Corncob:    
* Tends to output fewer results than other tools (i.e. DESeq2)
* Results generally better at capturing more abundant taxa     

Some additional tutorials/help from the developers of Corncob:
* [Corncob vignette tutorial](https://statdivlab.github.io/corncob/articles/corncob-intro.html)
* [Citation](https://projecteuclid.org/journals/annals-of-applied-statistics/volume-14/issue-1/Modeling-microbial-abundances-and-dysbiosis-with-beta-binomial-regression/10.1214/19-AOAS1283.full)

### Corncob - continuous variable
The following is code for using Corncob with a **continuous** variable. In this case, I was asking the question: *What taxa were differentially abundant in response to ammonium enrichment?*     
Corncob works right on a phyloseq object (must use raw counts), which I first adjust to remove any samples with "NA" values for ammonium. Corncob will not work in continuous mode if there are NA values. Corncob will also not work if you supply relative abundances. 
```
# Remove Ammonium values that are NAs and the associated samples. 
sample_data(ps)$missingnh4 <- is.na(sample_data(ps)$nh4)
ps.nh4.narm <- ps %>%
  subset_samples(missingnh4 == "FALSE")

# Try renaming all the NA taxa using the fantaxtic package - makes it easier to see the rank of unclassified taxa
ps.nh4.narm <- name_na_taxa(ps.benthic.nh4.narm, 
                                        na_label = "Unclassified <tax> (<rank>)")
```
In the following code, I want to test for the effect of ammonium (`nh4`) on the abundance of each taxon, so set the `formula_null = ~ 1` (null model) and the `formula = ~ nh4`. Since I am not interested in the effect of ammonium on variance of taxa, I set `phi.formula` and `phi.formula_null` to `~ nh4`. The test is `LRT` for likelihood ratio test. The `data = ` is where you put the phyloseq object. The `fdr_cutoff` is the false-discovery rate cutoff, which is generally set at 0.05. 
```
set.seed(1) # Set seed for reproducibility
nh4_narm.da <- differentialTest(formula = ~ nh4, 
                             phi.formula = ~ nh4,
                             formula_null = ~ 1,
                             phi.formula_null = ~ nh4,
                             test = "LRT", boot = FALSE,
                             data = ps.nh4.narm,
                             fdr_cutoff = 0.05)

plot(nh4_narm.da) # use the corncob plot function to investigate the output
```
The `plot()` function is limited in corncob. If you want to manipulate the corncob output in prep for graphing, take a look at some [functions Cynthia has created for saving the corncob output](https://github.com/CynthiaBecker/USVI-timeseries/blob/main/Reproduce_Figures_Code.md#generate-functions-used-in-analysis), and how she [applied the function](https://github.com/CynthiaBecker/USVI-timeseries/blob/main/Reproduce_Figures_Code.md#differential-abundance-test-in-corncob). 

### Corncob - categorical variable
Corncob will work with any number of categories. In this example, I am asking *What coral microbiome taxa were differentially abundant with coral health state?*. 
```
otu <- read.table("ASV_STT2020_filt_decontam.txt",sep="\t",header=TRUE, row.names=1)
taxon <- as.matrix(read.table("taxonomy_STT2020_nospecies_filt_decontam.txt", sep="\t", header=TRUE, row.names=1))
samples <- read.table("metadata_STT2020_filt_decontam.txt",sep="\t",header=T,row.names=1)

ASV = otu_table(otu, taxa_are_rows = FALSE)
TAX = tax_table(taxon)
META = sample_data(samples)

ps <- phyloseq(ASV, TAX, META)

# Set the levels. Corncob will automatically "choose" the control/reference level as the first one. 
# So in this case, I need to change the levels so "H" for healthy is the baseline level.
sample_data(ps)$healthstate <- factor(sample_data(ps2)$healthstate,levels=c("H","D"))

ps_mcav = subset_samples(ps, species == "MCAV")

set.seed(1)
mcav.da <- differentialTest(formula = ~ healthstate, 
                             phi.formula = ~ healthstate,
                             formula_null = ~ 1,
                             phi.formula_null = ~ healthstate,
                             test = "Wald", boot = FALSE,
                             data = ps_mcav,
                             fdr_cutoff = 0.05)

plot(mcav.da) # check out the results with the corncob plot function
```
Corncob also works well for "controlling" for different covariates. For example, say I know reef site is also influencing the microbiome of coral hosts. So what if I want to identify *taxa changing with healthstate* **when controlling for reef site?**. To do this, change the function with the following below. Now, by adding `reef_site` to both the `formula_null` and `formula`, you are controlling for the effect of reef site. 
```
mcav.da <- differentialTest(formula = ~ healthstate + reef_site, 
                             phi.formula = ~ healthstate + reef_site,
                             formula_null = ~ 1 + reef_site,
                             phi.formula_null = ~ healthstate + reef_site,
                             test = "Wald", boot = FALSE,
                             data = ps_mcav,
                             fdr_cutoff = 0.05)
```
## DESeq2

## ALDEx2