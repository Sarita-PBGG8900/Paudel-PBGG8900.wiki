## download the genome of sweetgum

```
https://figshare.com/articles/dataset/Genome_assembly_and_annotation_of_the_American_sweetgum_Liquidambar_styraciflua_/26076514
```
```
ml BWA/0.7.18-GCCcore-13.3.0
ml SAMtools/1.19.2-GCC-13.2.0
bwa index Lst.genome.fasta
```
```
samtools faidx Lst.genome.fasta
```
```
bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | samtools view -bSh -o SRR7774156_sorted.bam
```
```
ml SAMtools/1.6-GCC-11.2.0
samtools --help
```
```
flagstat: simple stats
```