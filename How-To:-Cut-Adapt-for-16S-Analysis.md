## Using cutadapt for 16S analysis requires a terminal (iTerm for Mac) and an SFTP (secure file transfer protocol) program (I use Cyberduck).

### **To access files via Cyberduck and HiPerGator (hpg):**

1. Open cyberduck and log into HiPerGator using your gatorlink credentials.

2. Your 16S reads will be in one of the folders in the shared folder. Find your reads. 

3. Your forward and reverse reads for each sample will be organized into a folder dedicated to that sample. In order to work with the reads, they must be taken out of their folders. Take the reads and move them into the larger folder. Alli found the code to do this on the command line or in your script before running cutadapt. Add another `/*` for each level of directory that needs to be moved (this depends on your starting point). The example below assumes you are starting at a directory that contains a directory of sequencing results (for example, you are in /blue/juliemeyer/share and you see listed a directory like NS3211....). 

```
mkdir /blue/juliemeyer/share/newdirectory
mv **/*/*.fastq.gz /blue/juliemeyer/share/newdirectory
```


4. Once reads are moved from their individual folders, transfer them to your own personal folder (don't forget the blanks!). This will be your working directory.

5. Find the text file in the shared folder named: preprocessV4Amplicons.txt. Do NOT MOVE the file into your working directory folder, but COPY the file here instead. I do this by downloading the file onto my desktop, then moving the file into my working directory folder.



### **Using the terminal to run cutadapt:**

1. Open up your terminal of choice. To log in, run: 
`ssh [username]@hpg.rc.ufl.edu`

2. You will be prompted to enter in your gatorlink password. From here, you should see a welcome message. Your prompt will look like:
`[r.howard@login3 ~]$`

3. You are now connected to a "login" node.

4. Reset your working directory to your folder with the fastq.gz files. Run: 
`cd/blue/juliemeyer/[username]/[filename]`

It should look something like this: `cd/blue/juliemeyer/r.howard/Panama_Hypoxia_2021_reads/`

5. To double check the files in your working directory, run:
`ls`

6. At this point, if you have any capital “R” in your file name, LOWERCASE them (excluding the R1 or R2). To do this, pick the “phrase” with the uppercase R to work with. For example, my samples had “STRI” in the filename.
To change the file, run:
`for file in *.fastq.gz ; do mv $file ${file//[formal file name]/[new file name]} ; done`

For example: `for file in *.fastq.gz ; do mv $file ${file//STRI/stri} ; done`

7. Check your files to make sure the file names have changed. Run:
`ls`

8. You are now ready to run cutadapt. First, open the preprocessing text file in your folder. Change the email from Julie’s to your own. 

9. Next, run:
`sbatch preprocessV4Amplicons.txt`

10. You will get an email with a job number saying that your job has begun. When the job has ended, you will get a second email saying that the job is complete. 

11. Refresh your working directory folder on Cyberduck. You should see a cutadapt folder here now. Go into the folder to make sure the process has worked. If you see your cut.fastq.gz files, you have successfully run cutadapt. 

12. Your samples are ready to use for downstream analysis. 
