```
#!/bin/bash
#SBATCH --job-name=Trimmomatic_NexteraPE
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

trimmomatic PE -threads 8 \
                GGATCACAGA_384D_E11_UGA19EF_file1.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file2.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file1.trim.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file1un.trim.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file2.trim.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file2un.trim.fastq \
                ILLUMINACLIP:$EBROOTTRIMMOMATIC/adapters/NexteraPE-PE.fa:2:30:10 \
                SLIDINGWINDOW:4:20 \
                MINLEN:30
```


```
#!/bin/bash
#SBATCH --job-name=Trimmomatic_TruSeq2PE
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

trimmomatic PE -threads 8 \
                GGATCACAGA_384D_E11_UGA19EF_file1.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file2.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file1.Trim.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file1un.Trim.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file2.Trim.fastq \
                GGATCACAGA_384D_E11_UGA19EF_file2un.Trim.fastq \
                ILLUMINACLIP:$EBROOTTRIMMOMATIC/adapters/TruSeq2-PE.fa:2:30:10 \
                SLIDINGWINDOW:4:20 \
                MINLEN:30
```
Fastqc_ TruSeq2-PE
```
#!/bin/bash
#SBATCH --job-name=fastQC_Trimmo_TruSeq2-PE
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=24gb
#SBATCH --time=08:00:00
#SBATCH --output=fastQC_Trimmo_TruSeq2-PE.%j.out
#SBATCH --error=fastQC_Trimmo_TruSeq2-PE.%j.err

module load FastQC/0.12.1-Java-11
fastqc -o Trimmo_fastqc_html GGATCACAGA_384D_E11_UGA19EF_file1.Trim.fastq
fastqc -o Trimmo_fastqc_html GGATCACAGA_384D_E11_UGA19EF_file2.Trim.fastq
```
Fastqc_NexteraPE-PE

```
#!/bin/bash
#SBATCH --job-name=fastQC_Trimmo_NexteraPE-PE
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=24gb
#SBATCH --time=08:00:00
#SBATCH --output=fastQC_Trimmo_NexteraPE-PE.%j.out
#SBATCH --error=fastQC_Trimmo_NexteraPE-PE.%j.err

module load FastQC/0.12.1-Java-11
fastqc -o Trimmo_fastqc_html GGATCACAGA_384D_E11_UGA19EF_file1.trim.fastq
fastqc -o Trimmo_fastqc_html GGATCACAGA_384D_E11_UGA19EF_file2.trim.fastq
```