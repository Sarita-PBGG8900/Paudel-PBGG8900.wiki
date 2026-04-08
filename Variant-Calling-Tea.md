## Demultiplex using `sabre.sh` in /scratch/sp66927/raw_data
```
#!/bin/bash
#SBATCH --job-name=sabre_d         # Job name
#SBATCH --partition=batch             # Partition (queue) name
#SBATCH --ntasks=1                    # Run on a single CPU
#SBATCH --mem=64gb                     # Job memory request
#SBATCH --time=02:00:00               # Time limit hrs:min:sec
#SBATCH --output=/scratch/sp66927/raw_data/results/sabre_demultiplex.%j.out    # Standard output log
#SBATCH --error=/scratch/sp66927/raw_data/results/sabre_demultiplex.%j.err     # Standard error log

#SBATCH --mail-type=END,FAIL          # Mail events (NONE, BEGIN, END, FAIL, AL>
#SBATCH --mail-user=sp66927@uga.edu  # Where to send mail (change username@uga.>

ml Sabre/2013-09-28-GCC-13.3.0
sabre pe -f LavUGATea_S25_L002_R1_001.fastq.gz -r LavUGATea_S25_L002_R2_001.fastq.gz -b GBS_new_barcodes.NsiI-MspI-289-384.txt \
-u unknown_barcode1.fastq.gz -w unknown_barcode2.fastq.gz
```
## Trimming with `cutadapt` for only two files 'B04'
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
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 20,20 -m 27 -o AACAGACATT_384D_B04_SochiN_trimmed_file1.fastq -p AACAGACATT_384D_B04_SochiN_trimmed_R2.fastq AACAGACATT_384D_B04_SochiN_file1.fastq AACAGACATT_384D_B04_SochiN_file2.fastq
```
## For all fastq files together `cutadapt.sh`
```
#!/bin/bash
#SBATCH --job-name=trim1
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=/scratch/sp66927/raw_data/3_Cutadapt.%j.out
#SBATCH --error=/scratch/sp66927/raw_data/3_Cutadapt.%j.err

cd /scratch/sp66927/raw_data/1_Demultiplex
ml cutadapt/4.9-GCCcore-13.3.0

for R1 in *_file1.fastq
do
    R2=${R1/_file1.fastq/_file2.fastq}

    cutadapt \
    -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
    -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
    -q 20,20 -m 27 \
    -o /scratch/sp66927/raw_data/3_Cutadapt/${R1} \
    -p /scratch/sp66927/raw_data/3_Cutadapt/${R2} \
    $R1 $R2
done
```
## Still, I saw the adapter and bases in the `fastqc_trim`, no improvement in quality.

### Fastqc of trimmed data in `4_Fastqc_trimmed`
```
#!/bin/bash
#SBATCH --job-name=fastQCTrim
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Trimmed.%j.out
#SBATCH --error=Trimmed.%j.err

cd /scratch/sp66927/raw_data/3_Cutadapt
module load FastQC/0.12.1-Java-11
fastqc -t 8 -o /scratch/sp66927/raw_data/4_Fastqc_trimmed *.fastq
```
## Fastqc of two reads 
```
#!/bin/bash
#SBATCH --job-name=fastQC_B04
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
fastqc -t 8 -o results_trimmed  AACAGACATT_384D_B04_SochiN_trimmed_file1.fastq AACAGACATT_384D_B04_SochiN_trimmed_file2.fastq
```
## Do multiqc in the folder where you have all your fastqc files in the console
```
ml MultiQC/1.28-foss-2024a
multiqc .
```
## Trimmomatic 
```
https://datacarpentry.github.io/wrangling-genomics/03-trimming.html
```
## Trimmomatic `trimmomatic.sh` script run in cutadapt `R1`
```
#!/bin/bash
#SBATCH --job-name=Trimmomatic
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Trimmomatic.%j.out
#SBATCH --error=Trimmomatic.%j.err

ml Trimmomatic/0.39-Java-17
trimmomatic PE AACAGACATT_384D_B04_SochiN_file1.fastq AACAGACATT_384D_B04_SochiN_file2.fastq \
                AACAGACATT_384D_B04_SochiN_file1.trim.fastq AACAGACATT_384D_B04_SochiN_file1un.trim.fastq \
                AACAGACATT_384D_B04_SochiN_file2.trim.fastq AACAGACATT_384D_B04_SochiN_file2un.trim.fastq \
                SLIDINGWINDOW:4:20 MINLEN:30 ILLUMINACLIP:TruSeq3-PE.fa:2:30:10
```
Next
```
#!/bin/bash
#SBATCH --job-name=Trimmomatic
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Trimmomatic.%j.out
#SBATCH --error=Trimmomatic.%j.err

ml Trimmomatic/0.39-Java-17
trimmomatic PE AACAGACATT_384D_B04_SochiN_file1.fastq AACAGACATT_384D_B04_SochiN_file2.fastq \
                AACAGACATT_384D_B04_SochiN_file1.trim.fastq                                    AACAGACATT_384D_B04_SochiN_file1un.trim.fastq \
                AACAGACATT_384D_B04_SochiN_file2.trim.fastq AACAGACATT_384D_B04_SochiN_file2un.trim.fastq \
                ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
                SLIDINGWINDOW:4:20 \
                MINLEN:30
```
```
/scratch/sp66927/raw_data/1_Demultiplex/1_Fastq_R1/AACAGACATT_384D_B04_SochiN_file1.trim.fastq
```
```
AACAGACATT_384D_B04_SochiN_file1un.trim.fastq 
```
From class 

```
#!/bin/bash
#SBATCH --job-name=read_group         # Job name
#SBATCH --partition=batch             # Partition (queue) name
#SBATCH --ntasks=1                    # Run on a single CPU
#SBATCH --mem=64gb                     # Job memory request
#SBATCH --time=02:00:00               # Time limit hrs:min:sec
#SBATCH --output=read_group.%j.out    # Standard output log
#SBATCH --error=read_group.%j.err     # Standard error log

#SBATCH --mail-type=END,FAIL          # Mail events (NONE, BEGIN, END, FAIL, AL>
#SBATCH --mail-user=sp66927@uga.edu  # Where to send mail (change username@uga.>
ml picard/3.3.0-Java-17
java -jar $EBROOTPICARD/picard.jar \
                AddOrReplaceReadGroups \
                I=mapped_SRR7774156_sorted.bam \
                O=Final_SRR7774156_sorted_read_groups.bam \
                RGSM=SRR7774156 \
                RGLB=SRR7774156 \
                RGPL=illumina \
                RGPU=@SRR7774156.1
```

```
ml  BWA/0.7.18-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
bwa index Final_SRR7774156_sorted_read_groups.bam
```