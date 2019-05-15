# Step 1 is always Quality Control
We use the "Minoche" filtering method from illumina-utils (https://github.com/merenlab/illumina-utils), followed by cutadapt (https://cutadapt.readthedocs.io/en/stable/) to make sure there are no illumina adaptor sequences on the raw reads (ICBR does NOT remove adaptors). To begin, create a config file for each of your samples.

`[general]
project_name = McAH
researcher_email = juliemeyer@ufl.edu
input_directory = /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/
output_directory = /ufrc/juliemeyer/juliemeyer/DISEASE_METAGENOMES_NS1448/


[files]
pair_1 = McAH_S14_L001_R1_001.fastq.gz, McAH_S14_L002_R1_001.fastq.gz, McAH_S14_L003_R1_001.fastq.gz, McAH_S14_L004_R1_001.fastq.gz
pair_2 = McAH_S14_L001_R2_001.fastq.gz, McAH_S14_L002_R2_001.fastq.gz, McAH_S14_L003_R2_001.fastq.gz, McAH_S14_L004_R2_001.fastq.gz`