# Commands (in teaching cluster)

```
/scratch/sp66927/tea
```
```
/scratch/sp66927/tea/Illumina_Seq_Data_Tea
```
# Codes to move folder from local to teaching cluster `/scratch/sp66927/tea`
```
scp -r ./Illumina_Seq_Data_Tea sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/tea
```
```
md5sum LavUGATea_S25_L002_R1_001.fastq.gz
md5sum LavUGATea_S25_L002_R2_001.fastq.gz
```

```
gunzip LavUGATea_S25_L002_R1_001.fastq.gz
gunzip LavUGATea_S25_L002_R2_001.fastq.gz
module load FastQC/0.12.1-Java-11
fastqc –o results LavUGATea_S25_L002_R1_001.fastq
fastqc –o results LavUGATea_S25_L002_R2_001.fastq
```
