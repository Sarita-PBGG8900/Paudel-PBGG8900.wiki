```
<img width="1078" height="867" alt="Screenshot 2026-05-03 at 9 22 57 AM" src="https://github.com/user-attachments/assets/37b5a5d5-f097-43a1-affd-92388b6d1cc7" />
```
```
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
## Fastp to trim the data
```
BEFORE demultiplexing (raw read):
TAGGTG + ATGCAT + insert....
barcode  NsiI

AFTER demultiplexing (what you see now):
TGCAT + insert....
 └── partial NsiI site leftover
``` 

```
zcat TAGGTG_384D_G10_Vmed06_file1_trimmed.fastq.gz | \
  awk 'NR%4==2' | cut -c1-15 | sort | uniq -c | sort -rn | head -20
```
### Output

```
58488 TGCATGCAAAATGCA
  40391 TGCATGGAAATGCGT
  38264 TGCATGGCTTAATCT
  35664 TGCATTGTATGCCCC
  33792 TGCATCTATCGCACC
  30793 TGCATGATGGCCGAG
  30067 TGCATGTCCCTCGGT
  28838 TGCATGATGATTAGG
  28702 TGCATTGTGTTGTGT
  28463 TGCATGGACAACTGT
  28083 TGCATAGGCTGCCTC
  26605 TGCATTTTATCGCGC
  24597 TGCATATTGCATCGT
  24512 TGCATATTGTTTGGG
  23507 TGCATCCATCGCACC
  19530 TGCATGTTGAAAGTA
  19500 TGCATTCATTGCATC
  19000 TGCATGATTTCTAAT
  18378 TGCATTACTTGTGTA
  18350 TGCATTTTGTCGCGA
```
## Checking the reads in `TAGGTG_384D_G10_Vmed06_file2_trimmed.fastq.gz`, MspI overhang (CGG)

```
zcat TAGGTG_384D_G10_Vmed06_file2_trimmed.fastq.gz | \
  awk 'NR%4==2' | cut -c1-15 | sort | uniq -c | sort -rn | head -20
```
```
89270 CGGTTTAGAGGTCCA
  59535 CGGTTTAGAGGTACA
  36390 CGGGAAAGGGTAGAC
  35644 CGGATTATCCATGAT
  32793 CGGTGGATTTCCGCG
  32428 CGGCTCACTACCTGA
  31562 CGGTTAGCGCGAATG
  28896 CGGCTCTGTCGGTCG
  28390 CGGTCATCCCATCCC
  22979 CGGACCAAGCTCAAC
  22060 CGGTACGCTCTGATA
  19942 CGGAGTGTCGGTGAC
  17834 CGGAAATGAAATTCG
  16650 GGGGGGGGGGGGGGG
  16419 CGGAACTCTAGTAAC
  16050 CGGCCAAAAACAGAG
  15940 CGGGCTAACTCCTAT
  14721 CGGGTACTCCAAGCC
  13948 CGGTGCATGCAAGAC
  13166 CGGGCTCGGCGCATC
```
### Command to count GGGGGG

```
zcat TAGGTG_384D_G10_Vmed06_file2_trimmed.fastq.gz | \
  awk 'NR%4==2' | grep -c "^GGGGGGGGG"
```
```
# Total reads
total=$(zcat TAGGTG_384D_G10_Vmed06_file2_trimmed.fastq.gz | awk 'NR%4==2' | wc -l)

# Low complexity G reads
gcount=$(zcat TAGGTG_384D_G10_Vmed06_file2_trimmed.fastq.gz | awk 'NR%4==2' | grep -c "^GGGGGGGGG")

# Print percentage
echo "Total reads: $total"
echo "GGGG reads: $gcount"
awk "BEGIN {printf \"Percentage: %.2f%%\n\", ($gcount/$total)*100}"
```
```
0.44%
```
```
scp sp66927@txfer.gacrc.uga.edu:'/scratch/sp66927/final_exam_2026/2_Fastqc_raw/*_fastqc.html' .
```