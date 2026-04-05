# Codes used in lab 03 for fastQC
```
md5sum arabidopsis.fa
```
e980217d80fec4f81ad847efe405b002  arabidopsis.fa

Phred score: above 30, good; below 30, red, not good; cannot be rectified by bioinformatics analysis, such a result will be obtained if library preparation is done by ourselves.
 GC content: If GC content is too high, the graph looks skewed and not good.
 N content: No color ambiguity, show N content, not common now, flat line if then good.
 MultiQC: If all green, then good.

```
/scratch/sp66927/lab
module spider SRA toolkit (how many versions of toolikit)
cd SRR7774156
/scratch/sp66927/lab/SRR7774156
prefetch SRR7774156
fasterq-dump --split-files SRR7774156.sra
interact
module load FastQC/0.12.1-Java-11
fastqc –o results SRR7774156_1.fastq
```


```
#!/bin/bash
#SBATCH --job-name=fastQC
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=24gb
#SBATCH --time=08:00:00
#SBATCH --output=fastQC.%j.out
#SBATCH --error=fastQC.%j.err

module load FastQC/0.12.1-Java-11
fastqc –o results_1 SRR7774218_1.fastq
fastqc –o results_2 SRR7774218_2.fastq
```

```
#!/bin/bash
#SBATCH --job-name=trim1
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=24gb
#SBATCH --time=08:00:00
#SBATCH --output=trim1.%j.out
#SBATCH --error=trim1.%j.err

ml cutadapt/4.9-GCCcore-13.3.0
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 20,20 -m 16 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774218_1.fastq SRR7774218_2.fastq
```

## My data 
```
#!/bin/bash
#SBATCH --job-name=trim1
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=/scratch/sp66927/raw_data/3_Cutadapt.%j.out
#SBATCH --error=/scratch/sp66927/raw_data/3_Cutadapt.%j.err

cd /scratch/sp66927/raw_data/1_Demultiplex
ml cutadapt/4.9-GCCcore-13.3.0
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 20,20 -m 28 -o /scratch/sp66927/raw_data/3_Cutadapt/*_file1.fastq -p /scratch/sp66927/raw_data/3_Cutadapt/*_file2.fastq *_file1.fastq *_file2.fastq
```
From chatgpt I used for trimming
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

mkdir -p /scratch/sp66927/raw_data/3_Cutadapt

for R1 in *_file1.fastq
do
    R2=${R1/_file1.fastq/_file2.fastq}

    cutadapt \
    -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
    -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
    -q 20,20 -m 28 \
    -o /scratch/sp66927/raw_data/3_Cutadapt/${R1} \
    -p /scratch/sp66927/raw_data/3_Cutadapt/${R2} \
    $R1 $R2
done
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
cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 20,20 -m 27 -o AACAGACATT_384D_B04_SochiN_trimmed_file1.fastq -p AACAGACATT_384D_B04_SochiN_trimmed_R2.fastq AACAGACATT_384D_B04_SochiN_file1.fastq AACAGACATT_384D_B04_SochiN_file2.fastq
```




## FatsQC of trimmed fastq

```
#!/bin/bash
#SBATCH --job-name=fastQC
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=/scratch/sp66927/raw_data/4_Fastqc_trimmed/.%j.out
#SBATCH --error=/scratch/sp66927/raw_data/4_Fastqc_trimmed/.%j.err

cd /scratch/sp66927/raw_data/3_Cutadapt

module load FastQC/0.12.1-Java-11
fastqc -t 8 -o /scratch/sp66927/raw_data/4_Fastqc_trimmed *.fastq
```





```
ml MultiQC/1.28-foss-2024a
multiqc .
```



```
cp trimmed_R1.fastq /work/pbgg8900/sp66927
cp trimmed_R2.fastq /work/pbgg8900/sp66927
```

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

### Forward and reverse pair for running `SRR7774156_1.fastq` and `SRR7774156_2.fastq` files name.

Output in html format.  `SRR7774156_1_fastqc.html` 

## Export the results on your local computer `/Users/ugawoody/Desktop`  from `/scratch/sp66927/lab/SRR7774156`to view the results.

```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/SRR7774156/SRR7774156_1_fastqc.html / .
```

Move the `html` from the `/Users/ugawoody/Desktop` directory to PBGG8900.
```
mv SRR7774156_1_fastqc.html  /Users/ugawoody/Desktop/PBGG8900
```
```
AACAGACATT_384D_B04_SochiN_trimmed_file2.fastq
AACAGACATT_384D_B04_SochiN_trimmed_file1.fastq
```