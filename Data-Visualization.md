### [BiG-SCAPE](https://git.wageningenur.nl/medema-group/BiG-SCAPE/wikis/home)
BiG-SCAPE is a tool used for mining Biosynthetic Gene Clusters (BGCs) from large sets of (meta)genomes and groups them into Gene Cluster Families(GCFs). Generally, the (meta)genomes are identified clusters from using antiSMASH. There are 4 main steps for using BiG-SCAPE

1. Install Curl
2. Install Docker
3. Install BiG-SCAPE
4. Running BiG-SCAPE 

### 1. Install Curl
Curl is a terminal command for transferring information through URL's. You can check if you already have curl by using

      curl -V

If you don't already have it you can download it [here](https://curl.haxx.se/download.html)

### 2. Installing Docker

The makers of BiG-SCAPE recommend using a virtualization software called [Docker](https://www.docker.com/) to run the program. This is most likely due to the setup involved in the program. Linked is the Docker [installation](https://docs.docker.com/install/) page. For more information check out their [tutorial](https://docs.docker.com/get-started/). 

### 3. Installing BiG-SCAPE

Open up your terminal, or command line and create a directory for your BiG-SCAPE executable. Note that the ~ denotes your HOME directory, but you can place the file anywhere for organizational purposes.
``` shell
mkdir -p ~/BiGSCAPE/{bin} # not required if file already exists 
curl -q https://git.wageningenur.nl/medema-group/BiG-SCAPE/raw/master/run_bigscape > ~/BiGSCAPE/bin/run_bigscape 
chmod a+x ~/BiGSCAPE/bin/run_bigscape 
~/BiGSCAPE/bin/run_bigscape  #if you are inside of your BiGSCAPE/bin folder you can simply use ./run_bigscape to run the executable
```

### 4. Running BiG-SCAPE
First, check to make sure that Docker is running. Then separate your GenBank files into some kind of _input folder_, in the example, this folder is called _gbks_ but you could name it anything. While you can run BiG-SCAPE on whole genomes, it is preferable to use the GenBank files of clusters produced by antiSMASH. You can name your output file anything that you like.
``` shell
~/BiGSCAPE/bin/run_bigscape gbks outputFile 
#if you are inside of your BiGSCAPE/bin folder you can simply use ./run_bigscape to run the executable
```

### Results
BiG-SCAPE produces a wealth of files. Click on the index.html found within your outputFile to be taken to an offline interactive webpage for you to view your results. Because this page is offline, if you add any files to the _gbks folder_ after you've run BiG-SCAPE, you will need to **rerun** the program to see the updated changes.

### Further Reading/Resources
* [Installation Tutorial](https://nselem.github.io/bigscape-corason/installation/)
* [Other example Tutorial](https://nselem.github.io/bigscape-corason/tutorial/)
* [BiG-SCAPE Wiki](https://git.wageningenur.nl/medema-group/BiG-SCAPE)
