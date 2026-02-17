# codes used in lab 03
```
md5sum arabidopsis.fa
```
e980217d80fec4f81ad847efe405b002  arabidopsis.fa

Phred score: above 30, good; below 30, red, not good; cannot be rectified by bioinformatics analysis, such result will obtain if library preparation by done our self) 
GC content: too high, skewed, not good
N content: no color ambiguous, will show N content, not common now, flat line if then good
## MultiQC
If all green, then good.

```
/scratch/sp66927/lab
cd SRR7774156
/scratch/sp66927/lab/SRR7774156
prefetch SRR7774156
fasterq-dump --split-files SRR7774156.sra
interact
```
Forward and reverse pair for running ..._1.fastq and ..._2.fastq
SRR7774156_1.fastq
SRR7774156_2.fastq

```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/SRR7774156/SRR7774156_1_fastqc.html / .
```
`/Users/ugawoody/Desktop`: directory where I downloaded the .html file, and from this directory, I moved to PBGG8900. I used the following command 
```
mv SRR7774156_1_fastqc.html  /Users/ugawoody/Desktop/PBGG8900
```
