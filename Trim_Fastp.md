## The following codes still produce a red flag for per-base sequence content, but a green flag for the adapter content.
 
```
#!/bin/bash
#SBATCH --job-name=fastp_fastqc
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32gb
#SBATCH --time=12:00:00
#SBATCH --output=fastp_fastqc.%j.out
#SBATCH --error=fastp_fastqc.%j.err
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu

# Load modules
ml fastp/0.23.4-GCC-13.2.0
ml FastQC/0.12.1-Java-11

# Define directories
INPUTDIR=/scratch/sp66927/raw_data/3_Cutadapt
TRIMDIR=/scratch/sp66927/raw_data/7_fastP_trim
FASTQCDIR=/scratch/sp66927/raw_data/8_fastP_trimmed_fastQC

# Create output directories
mkdir -p "$TRIMDIR"
mkdir -p "$FASTQCDIR"

echo "Job started at: $(date)"

# Loop through all file1 reads
for R1 in "$INPUTDIR"/*_file1.fastq; do
    SAMPLE=$(basename "$R1" _file1.fastq)
    R2="$INPUTDIR/${SAMPLE}_file2.fastq"

    # Check that mate file exists
    if [ ! -f "$R2" ]; then
        echo "Mate file missing for $R1"
        continue
    fi

    echo "Processing sample: $SAMPLE"

    # Output files
    OUT1="$TRIMDIR/${SAMPLE}_file1.trimmed.fastq"
    OUT2="$TRIMDIR/${SAMPLE}_file2.trimmed.fastq"
    HTML="$TRIMDIR/${SAMPLE}.fastp.html"
    JSON="$TRIMDIR/${SAMPLE}.fastp.json"

    # Run fastp
    fastp \
        -i "$R1" \
        -I "$R2" \
        -o "$OUT1" \
        -O "$OUT2" \
        --adapter_sequence AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
        --adapter_sequence_r2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
        --thread 8 \
        --html "$HTML" \
        --json "$JSON"
# Run FastQC on trimmed files
fastqc -o "$FASTQCDIR" "$OUT1" "$OUT2"

done

echo "Job finished at: $(date)"
```
```
#!/bin/bash
#SBATCH --job-name=fastp_fastqc
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32gb
#SBATCH --time=12:00:00
#SBATCH --output=fastp_fastqc.%j.out
#SBATCH --error=fastp_fastqc.%j.err
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu

# Load modules
ml fastp/0.23.4-GCC-13.2.0
ml FastQC/0.12.1-Java-11

# Define directories
INPUTDIR=/scratch/sp66927/raw_data/3_Cutadapt
TRIMDIR=/scratch/sp66927/raw_data/9_Fastq_Fastp_Trimmed_Part2
FASTQCDIR=/scratch/sp66927/raw_data/10_Fastqc_Fastp_Trimmed_Part2

# Create output directories
mkdir -p "$TRIMDIR"
mkdir -p "$FASTQCDIR"

echo "Job started at: $(date)"

# Loop through all file1 reads
for R1 in "$INPUTDIR"/*_file1.fastq; do
    SAMPLE=$(basename "$R1" _file1.fastq)
    R2="$INPUTDIR/${SAMPLE}_file2.fastq"

    # Check that mate file exists
    if [ ! -f "$R2" ]; then
        echo "Mate file missing for $R1"
        continue
    fi

    echo "Processing sample: $SAMPLE"

    # Output files
    OUT1="$TRIMDIR/${SAMPLE}_file1.trimmed.fastq"
    OUT2="$TRIMDIR/${SAMPLE}_file2.trimmed.fastq"
    HTML="$TRIMDIR/${SAMPLE}.fastp.html"
    JSON="$TRIMDIR/${SAMPLE}.fastp.json"

    # Run fastp
    fastp \
        -i "$R1" \
        -I "$R2" \
        -o "$OUT1" \
        -O "$OUT2" \
        --adapter_sequence AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
        --adapter_sequence_r2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT \
        --thread 8 \
--detect_adapter_for_pe \
  --trim_front1 5 \
  --trim_front2 3 \
  --trim_tail1 1 \
  --low_complexity_filter \
  --complexity_threshold 30 \
  --cut_mean_quality 20 \
  --length_required 30 \
  --correction \
--html "$HTML" \
        --json "$JSON"

# Run FastQC on trimmed files
fastqc -o "$FASTQCDIR" "$OUT1" "$OUT2"

done

echo "Job finished at: $(date)"

```