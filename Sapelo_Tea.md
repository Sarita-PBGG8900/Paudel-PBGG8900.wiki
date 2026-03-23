```
ssh sp66927@sapelo2.gacrc.uga.edu
cd ./workDir
```
```
/home/sp66927/workDir/tea

/home/sp66927/workDir/tea/Illumina_Seq_Data_Tea
```
## To move folder from local computer to sapelo2 cluster

```
scp -r ./Illumina_Seq_Data_Tea sp66927@xfer.gacrc.uga.edu:/home/sp66927/workDir/tea
```
```
scp -r ./LavUGATea_S25_L002_R2_001.fastq.gz sp66927@xfer.gacrc.uga.edu:/home/sp66927/workDir/tea/Illumina_Seq_Data_Tea
```

```
md5sum LavUGATea_S25_L002_R1_001.fastq.gz
```

```
md5sum LavUGATea_S25_L002_R2_001.fastq.gz
```
```
gunzip LavUGATea_S25_L002_R1_001.fastq.gz
```
```
gunzip LavUGATea_S25_L002_R2_001.fastq.gz
```
```
#!/bin/bash
#SBATCH --job-name=tea_fastQC         # Job name
#SBATCH --partition=batch             # Partition (queue) name
#SBATCH --ntasks=1                    # Run on a single CPU
#SBATCH --mem=1gb                     # Job memory request
#SBATCH --time=02:00:00               # Time limit hrs:min:sec
#SBATCH --output=tea_fastQC.%j.out    # Standard output log
#SBATCH --error=tea_fastQC.%j.err     # Standard error log

#SBATCH --mail-type=END,FAIL          # Mail events (NONE, BEGIN, END, FAIL, AL>
#SBATCH --mail-user=sp66927@uga.edu  # Where to send mail (change username@uga.>

cd /home/sp66927/workDir/tea/Illumina_Seq_Data_Tea
module load FastQC/0.12.1-Java-11
fastqc –o results LavUGATea_S25_L002_R1_001.fastq
fastqc –o results LavUGATea_S25_L002_R2_001.fastq
```

```
ml MultiQC/1.28-foss-2024a
multiqc .
```
## From Sapelo cluster `/home/sp66927/workDir/tea/Illumina_Seq_Data_Tea` to the local computer `/Users/ugawoody/Desktop/PBGG8900`

```
scp sp66927@xfer.gacrc.uga.edu:/home/sp66927/workDir/tea/Illumina_Seq_Data_Tea/LavUGATea_S25_L002_R2_001_fastqc.html / .
```

```
scp sp66927@xfer.gacrc.uga.edu:/home/sp66927/workDir/tea/Illumina_Seq_Data_Tea/LavUGATea_S25_L002_R1_001_fastqc.html / .
```

```
scp sp66927@xfer.gacrc.uga.edu:/home/sp66927/workDir/tea/Illumina_Seq_Data_Tea/multiqc_report_1.html / .
```
Check the inline or index (if the first 6-12 bases of many reads look like the same pattern (e.g., many reads start with the same 8bp)

```
zcat LavUGATea_S25_L002_R1_001.fastq.gz | head -n 8
```

```
zcat LavUGATea_S25_L002_R1_001.fastq.gz | awk 'NR%4==2{print substr($0,1,8)}' | sort | uniq -c | sort -nr | head
```
```
module spider sabre
ml Sabre/2013-09-28-GCC-13.3.0
sabre -h
```
```
LavUGATea_S25_L002_R1_001.fastq.gz | head -20
zgrep -m 5 '^AACCTA' LavUGATea_S25_L002_R1_001.fastq.gz
zgrep -m 5 '^GATCAT' LavUGATea_S25_L002_R1_001.fastq.gz
Raw_Data$ zgrep -m 5 '^CCAGGCAACA' LavUGATea_S25_L002_R1_001.fastq.gz
```
```
barcode1 barcode1_output_file1.fastq barcode1_output_file2.fastq
barcode2 barcode2_output_file1.fastq barcode2_output_file2.fastq
etc...
```

```
#!/bin/bash
#SBATCH --job-name=demultiplex         # Job name
#SBATCH --partition=batch             # Partition (queue) name
#SBATCH --ntasks=1                    # Run on a single CPU
#SBATCH --mem=40gb                     # Job memory request
#SBATCH --time=02:00:00               # Time limit hrs:min:sec
#SBATCH --output=demultiplex.%j.out    # Standard output log
#SBATCH --error=demultiplex.%j.err     # Standard error log

#SBATCH --mail-type=END,FAIL          # Mail events (NONE, BEGIN, END, FAIL, AL>
#SBATCH --mail-user=sp66927@uga.edu  # Where to send mail (change username@uga.>

ml sabre/2013-09-28-GCC-13.3.0
sabre pe -f LavUGATea_S25_L002_R1_001.fastq.gz -r LavUGATea_S25_L002_R2_001.fastq.gz -b GBS_new_barcodes.NsiI-MspI-289-384.txt \
-u unknown_barcode1.fastq.gz -w unknown_barcode2.fastq.gz
```
```
/scratch/sp66927/raw_data
```
## Here `-c' tells `sabre` to check/correct barcodes(strict matching), high accuracy demultiplexing. I did not add .gz here, `-c to remove barcode`.
```
ml sabre/2013-09-28-GCC-13.3.0
sabre pe -c -f LavUGATea_S25_L002_R1_001.fastq.gz -r LavUGATea_S25_L002_R2_001.fastq.gz -b GBS_new_barcodes.NsiI-MspI-289-384.txt \
-u unknown_barcode1.fastq -w unknown_barcode2.fastq
```
## Below codes allow maximum mismatches in barcode matching, allowing up to 2 mismatches

```
ml sabre/2013-09-28-GCC-13.3.0
sabre pe -m 2 -f LavUGATea_S25_L002_R1_001.fastq.gz -r LavUGATea_S25_L002_R2_001.fastq.gz -b GBS_new_barcodes.NsiI-MspI-289-384.txt \
-u unknown_barcode1.fastq -w unknown_barcode2.fastq
```
#### sabre pe takes two paired-end files and a barcode data file as input and outputs the reads demultiplexed into separate paired-end files using the file names from the data file. The barcodes will be stripped from the reads and the quality values of the barcode bases will also be removed. Any reads with unknown barcodes get put into the "unknown" files specified on the command line. It also has an option (-c) to remove barcodes from both files.
Using this option means that if sabre finds a barcode in the first file, it assumes the paired read in the other file has the same barcode and will strip it (along with the quality values).
The -m option allows for mismatches in the barcodes.


### Count reads in unknown file 

```
wc -l unknown_barcode1.fastq
wc -l unknown_barcode2.fastq
```
```
echo "$(wc -l < unknown_barcode1.fastq) / 4" | bc
```
## calculate % of unknown reads, 64% in unknown reads in `unknown_barcode1.fastq.gz`

```
unknown=$(($(wc -l < unknown_barcode1.fastq.gz)/4))
total=$(($(wc -l < LavUGATea_S25_L002_R1_001.fastq.gz)/4))

echo "scale=2; ($unknown/$total)*100" | bc
```
#### 84 % in `unknown_barcode2.fastq.gz`
```
unknown=$(($(wc -l < unknown_barcode2.fastq.gz)/4))
total=$(($(wc -l < LavUGATea_S25_L002_R2_001.fastq.gz)/4))

echo "scale=2; ($unknown/$total)*100" | bc 
```

## if .gz (I did not do that)
```
echo "scale=2; $(unknown_barcode1.fastq | wc -l)/$(zcat LavUGATea_S25_L002_R1_001.fastq.gz | wc -l)*100" | bc
```
## For paired-end reads

```
module spider cutadapt
ml cutadapt/4.9-GCCcore-13.3.0
```
```
cutadapt -a AGATCGGAAGAG -A AGATCGGAAGAG -o output_R1.fastq -p output_R2.fastq input_R1.fastq input_R2.fastq
```





