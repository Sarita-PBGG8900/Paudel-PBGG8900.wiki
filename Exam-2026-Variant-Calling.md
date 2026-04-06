## Codes for exam_PBGG8900

```
gunzip Va3.fq.gz
```
```
chmod 777 Va3.fq
```

## Fastqc of raw data
```
#!/bin/bash
#SBATCH --job-name=ExamfastQC_raw
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=fastqc_04.%j.out
#SBATCH --error=fastqc_04.%j.err

module load FastQC/0.12.1-Java-11
fastqc -t 8 -o 1_Fastqc_raw Va3.fq
```
```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/final_exam_2026/1_Fastqc_raw/Va3_fastqc.html .
```
```
#!/bin/bash
#SBATCH --job-name=Trim_B04
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Trim_B04.%j.out
#SBATCH --error=Trim_B04.%j.err

ml cutadapt/4.9-GCCcore-13.3.0
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -q 20,20 -m 30 -o trimmed_Va3_file1.fastq Va3.fq 
```
