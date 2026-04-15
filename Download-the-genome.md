## sweetgum genome link from NCBI
```
https://trace.ncbi.nlm.nih.gov/Traces/?run=SRR29334813
```
## 
```
module spider SRA toolkit
ml SRA-Toolkit/3.2.0-gompi-2024a
```

```
prefetch SRR29334813
```
```
cd SRR29334813
```
```
fasterq-dump --split-files SRR29334813.sra
```
Index the reference genome
```
bwa index Tcacao_523_v2.Chrom.0.fa
```
```
https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/041/721/615/GCA_041721615.1_ASM4172161v1/
```
