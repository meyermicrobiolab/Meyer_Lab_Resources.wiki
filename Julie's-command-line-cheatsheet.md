## Misc. command line tricks

### Basics
. current directory
.. parent directory
~ home directory

### merge files, can be any number of input files
cat file1 file2 > newfile 
cat *_R1_*.fastq.gz > Halo_R1.fastq.gz

### split files based on number of lines (use multiples of 4 for .fastq files) or by size
split -l [# of lines] file
split -b [# of bytes] file

### count sequences in a fasta file (does not work on fastq files)
grep -c "^>" file.fa
 
### count sequences in a fastq file
grep -c "^+" file.fastq

### Remove windows carriage returns on the command line
sed 's/^M/\n/g' file_in > file_out

[You MUST type this in, not cut and paste. To get ^M, hold down CTRL then hit V then M]










