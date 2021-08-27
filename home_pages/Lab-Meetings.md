### Friday, 08/27/21
Agenda:
* Quick "state of the lab" by JM
* Everyone will give a quick update to the group of what they are working on
* Review [lab expectations](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/wiki/Meyer-Lab-Expectations) and [best practices](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/wiki/Best-Practices-in-the-Lab)
* Discuss frequency/content of upcoming lab meetings.

[zoom recording](https://ufl.zoom.us/rec/share/gp-4PSaIX0b2l8GWoMuYQpUl0o0hHOfJwzM6kGfbZZk0fXPzyu5IpZ1rCv7Xr1zk.CIAHJT_-PpgFEZ-L?startTime=1630080664000)



### 07/20/21
Discussion of [Nearing paper](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-021-01059-0) on microbiome study biases

[zoom recording](https://ufl.zoom.us/rec/play/Z5upVR79N_i4021EGLoZSVpHcvMldeIR3h3E-s8e1dS-twwlGqxO82FOrUhR1QXUQnUxhH_8CeogCLms.19_m0PCQ0RVTQNNz)

Potential follow-up papers to read:

* [Pratte & Kellogg 2021](https://www.frontiersin.org/articles/10.3389/fmars.2021.684161/full) preservation & extraction in coral microbiome 

* [Salter et al 2014](https://bmcbiol.biomedcentral.com/articles/10.1186/s12915-014-0087-z) kit contaminants

* [Gloor et al 2017](https://www.frontiersin.org/articles/10.3389/fmicb.2017.02224/full) compositional data

* [McMurdie & Holmes 2014](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003531) Waste not, want not (don't do subsampling of reads)


### 06/15/21
Emilee will give a presentation on her internship

[Zoom recording](https://ufl.zoom.us/rec/play/1djcn6odY3DY-oge7Oi4h7YHOiD47Qxjfovsxty07W0YBA29KlA04ksz3jjtP3uP4JKqg6T8FvU_LwDI.mzGd9KWOgZ4XPr1r)



### 05/18/21
Monica & Rachel gave early practice talks of their ICRS presentations

[Zoom recording](https://ufl.zoom.us/rec/share/NCX9vbR7WedRgaR7qbtt9jU32PhhgIEoU9GKHIlm0UFW0rNuUWw9Zsg1K_S0XoPA.sR7fUzs1UcQrxIuo)


### 04/20/21
Bioinformatics Workshop III: Making publication-ready figures using R and Inkscape

[Get Inkscape here](https://inkscape.org/release/inkscape-1.0.2/)

[Zoom recording](https://ufl.zoom.us/rec/share/MEKB7fwiLkTQq4ehAJ7abfXIN7ShoJhl-GISE1Z8RZtux4eVq6G4dIAcgIj7YQ.bx9Ti3IsOwPwMzuV)

[Riffomonas youtube channel (Pat Schloss)](https://www.youtube.com/channel/UCGuktEl5InrcxPfCjmPWxsA)

Thank you, Sara! ---> [how to export plots as .svg, .png, .jpeg, .tiff, etc.](https://r-coder.com/save-plot-r/): the link (toward the bottom of the page) has other options for tweaking your exports, in my example below, I have only dictated the width, but the link shows how to add a background color, size of the page, etc. This turns out to be very similar to  exporting a pdf.

```r
# name the pdf to be exported
pdf("kor.pdf",width=11)

#plotting commands
p2<-ggplot(KORmetadat,aes(Date,CopyPERng))+
  geom_boxplot()+
  geom_jitter(aes(color=HealthState))+
  facet_grid(.~Treatment)+
  theme(axis.title.x=element_blank())+
  theme_bw()+
  theme(text=element_text(size=24,face="bold"))+
  ylab("copies of korormicin per ng DNA")+
  scale_color_manual(values=palette)
p2

#close the graphics device
dev.off()
```

```r
# name the svg to be exported (for inkscape)
svg("kor.svg",width=11)

#plotting commands
p2<-ggplot(KORmetadat,aes(Date,CopyPERng))+
  geom_boxplot()+
  geom_jitter(aes(color=HealthState))+
  facet_grid(.~Treatment)+
  theme(axis.title.x=element_blank())+
  theme_bw()+
  theme(text=element_text(size=24,face="bold"))+
  ylab("copies of korormicin per ng DNA")+
  scale_color_manual(values=palette)
p2

#close the graphics device
dev.off()
```



### 03/23/2021
Bioinformatics Workshop II: Genome Assembly, following the [Basic Genomics Workflow](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/wiki/Basic-Genomics-Workflow)

[List of Probiotic Genomes to Assemble](https://uflorida-my.sharepoint.com/:x:/g/personal/juliemeyer_ufl_edu/EXjNkjEa0NRPmBfDwZBUSpoBhb3htrT4TIvvp0z38YgMew?e=iU1UP9)

[Zoom recording 1 (group meeting)](https://youtu.be/5WDd2RRV2EQ)

[Zoom recording 2 (follow-up steps)](https://ufl.zoom.us/rec/share/JlDFChpWAKoUc6DVpAzp0mbMtDUNvQsngdIkai9mT94a_FGWa8kznA5Dp1S8p-MK.wJ0B0agbQDaOcR86?startTime=1616589685000)



### 02/23/2021
Bioinformatics Workshop I: Amplicons

Working on small dataset from a tank-based [probiotics trial](https://github.com/meyermicrobiolab/Probiotics_Trials)

[Zoom recording](https://ufl.zoom.us/rec/share/c5CWzXrSv5DL8Q3En4B7yu280xt_kbgI0xEc04Aw2_C7WgbwW2rXspsQsEsYvM_e.PDD-vcLs-ii76coB)

### 12/18/2020
Outdoor potluck at Depot Park

### 11/20/2020
Monica will present on the disease outbreak in the coral nursery in Little Cayman

### 10/16/2020
Alli lead discussion of [sea star wasting disease preprint](https://www.biorxiv.org/content/10.1101/2020.07.31.231365v2)

### 09/18/2020
Julie presented seagrass microbiome data

### 08/21/2020
Discussion of two related papers:
* [Claar paper](https://onlinelibrary.wiley.com/doi/abs/10.1111/mec.15494)
* [Roitman paper](https://link.springer.com/article/10.1007%2Fs00338-020-01951-5)

### 07/17/2020
Send-off for Anya

### 06/19/2020
Anya presented her recent work on the disease outbreak (summer 2019) in the coral nursery in Little Cayman

### 05/15/2020
Jessica led us in trying out elevator pitches

### 04/17/2020
DeVante' led discussion on Aiptasia paper: https://www.frontiersin.org/articles/10.3389/fmicb.2019.00975/full

Recent paper on microbiomes of new Australian lineages of Aiptasia: https://animalmicrobiome.biomedcentral.com/articles/10.1186/s42523-020-00029-5

### 03/19/2020
Rachel led discussion on symbiosis/microscopy paper: https://mbio.asm.org/content/11/2/e02626-19

### 02/21/2020
Julie led discussion on temporal variation in Acropora: https://www.frontiersin.org/articles/10.3389/fmicb.2019.01775/full

### no January 2020 lab meeting b/c of travel to Little Cayman

### 12/20/2019
Writing Science Chapters 13-18 (end)

### 11/15/2019
Minor lab notes: EtBr, gloves, lab computer
End of year goal: finish IDPs, plans for 2020
updates on wiki: [funding for grad students](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/wiki/Graduate-Student-Funding-Opportunities)
Writing Science Chapters 9,10,11,12

### 10/18/2019
Jessica will talk about the importance of lab notebooks & standard practices in industry
Writing Science Chapters 5,6,7,8

### 09/20/2019
[Lab safety, Gator Tracs login](https://labcliq.com/home.cfm), protocols check
[Register for Florida Genetics Symposium](http://ufgi.ufl.edu/florida-genetics-symposium-2019/)
Writing Science Chapters 2,3,4

### 08/16/2019
[lab meeting agenda](https://github.com/meyermicrobiolab/Meyer_Lab_Resources/wiki/Lab-Meeting-8-16-2019-agenda)
