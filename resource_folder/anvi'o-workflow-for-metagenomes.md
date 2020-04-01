**WORK IN PROGRESS**

Assuming you have quality filtered your sequencing reads and completed metagenome assembly.

Step 1. Simplify definition lines of fasta of assembled metagenome. There are multiple ways to do this, here is using a script in binsanity.
```
# simplify the definition lines of the fasta file
module load binsanity
simplify-fasta -i /ufrc/juliemeyer/juliemeyer/DiseaseMetagenomes_NS1448/McAH_megahit_out/final.contigs.fa -o /ufrc/juliemeyer/juliemeyer/DiseaseMetagenomes_NS1448/McAH_simple.fasta

```

Step 2. Map reads to simple fasta file and sort bam alignment file. You only need the sorted bam file at the end, you can delete the rest of the bowtie2 files when it has finished.

```
module load bowtie2
mkdir McAH_map/
cd McAH_map/
bowtie2-build -f ../McAH_simple.fasta map_McAH
bowtie2 -q --phred33 -x map_McAH -1 ../McAH-QUALITY_PASSED_R1_cut.fastq.gz -2 ../McAH-QUALITY_PASSED_R2_cut.fastq.gz -S map_McAH.sam

module load samtools
samtools view -bS -o map_McAH.bam map_McAH.sam
samtools sort map_McAH.bam -o map_McAH_sort.bam
samtools index map_McAH_sort.bam
```

Step 3. Annotate simple fasta with prokka using metagenome option

```
module load prokka
prokka --metagenome --outdir McAH_prokka/ --prefix McAH McAH_simple.fasta
```

Files needed going into anvi'o: simple fasta, sorted bam, prokka.gff