# Analytical pipeline to prepare Resistance Research Consortium _Orbicella faveolata_ bacterial metagenomes for meta-analysis

## Starting files
* co-assembly of 45 coral colonies from the Coral ECA (ECA) - now called the Kristin Jacobs Coral Reef Ecosystem Conservation Area
* co-assembly of 44 coral colonies from the Lower Keys (FLK) - 3 of these colonies are _Orbicella franksi_
* directory of "noneuk" reads - sequencing reads that were previously mapped against the genomes of _Orbicella faveolata_ and algal symbiont genomes (_Breviolum_, _Cladicopium_, _Durisdinium_)

## Step 1: Classify and separate prokaryotic versus eukaryotic contigs in the co-assemblies
I installed EukRep on my mac

First via conda following the instructions at https://github.com/patrickwest/EukRep

After successful installation, activate the conda environment PRIOR to executing the script
From your command line app (I use iTerm2):

`conda activate eukrep-env`

Record your version for papers

`EukRep --version`

I used EukRep 0.6.7.

Navigate to the main directory containing the coassemblies and execute EukRep. The input is the original coassembly and the output will be two new fastas - one containing the eukaryotic contigs and one containing the prokaryotic contigs.

`EukRep -i ECA_OFAV_MG_coassembly.final.contigs.fa -o ECA_euk.fa --prokarya ECA_prok.fa`

This coassembly was 2.9 GB. The EukRep took about 1 hour to run.

Count the number of contigs in each of the new fastas that EukRep created.

`grep -c "^>" ECA_euk.fa`

There were 167,184 eukaryotic contigs in the ECA coassembly. (20%)

`grep -c "^>" ECA_prok.fa`

There were 669,135 prokaryotic contigs in the ECA coassembly. (80%)

Now do the same for the FLK coassembly.

`EukRep -i FLK_OFAV_MG_coassembly.final.contigs.fa -o FLK_euk.fa --prokarya FLK_prok.fa`
`grep -c "^>" FLK_euk.fa`
`grep -c "^>" FLK_prok.fa`

## Step 2: Mapping the original "noneuk" reads to the eukaryotic contigs from EukRep and remove the eukaryotic-mapping reads.

