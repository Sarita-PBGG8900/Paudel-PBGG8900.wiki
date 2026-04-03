## Codes used for the FastQC Lab
```
/scratch/sp66927/lab/SRR7774156
nano fast2QC.sh
sbatch nano fast2QC.sh
```
## `Nano script` for the `fastQC`
```
#!/bin/bash
#SBATCH --job-name=fastQC
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=fastQC.%j.out
#SBATCH --error=fastQC.%j.err

cd /scratch/sp66927/lab/SRR7774156
module load FastQC/0.12.1-Java-11
fastqc –o results SRR7774156_2.fastq
```

### Move the `SRR7774156_2_fastqc.html` file from the teaching cluster `/scratch/sp66927/lab/SRR7774156`to the local computer `/Users/ugawoody/Desktop/PBGG8900`.
```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/SRR7774156/SRR7774156_2_fastqc.html / .
```
## SAM BAM Alignment Read alignment
```
#!/bin/bash
#SBATCH --job-name=bwa
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=bwa.%j.out
#SBATCH --error=bwa.%j.err

ml SAMtools/1.21-GCC-13.3.0
bwa mem Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | samtools view -bSh -o SRR7774156_sorted.bam

```