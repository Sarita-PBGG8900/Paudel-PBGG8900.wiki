##Fastq_Trim

```
#!/bin/bash
#SBATCH --job-name=cutadapt_trim
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Cutadapt.%j.out
#SBATCH --error=Cutadapt.%j.err

# ── Define paths ──
INPUTDIR=/scratch/sp66927/final_exam_2026/1_Fasta
OUTPUTDIR=/scratch/sp66927/final_exam_2026/3_Cutadapt

# ── Load module ──
ml cutadapt/4.9-GCCcore-13.3.0

# ── Create output directory if it doesn't exist ──
mkdir -p "$OUTPUTDIR"

# ── Run Cutadapt on all single-end .fq.gz files ──
echo "Starting Cutadapt trimming..."
echo "Timestamp: $(date)"

for R1 in "$INPUTDIR"/*.fq.gz; do
    SAMPLE=$(basename "$R1")
    echo "Processing: $SAMPLE"

    cutadapt \
        -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
        -q 30,30 \
        -m 27 \
        -j 8 \
        -o "$OUTPUTDIR/${SAMPLE}" \
        "$R1"

    echo "Done: $SAMPLE"
done

echo ""
echo "Cutadapt trimming completed at: $(date)"
echo "Trimmed files saved to: $OUTPUTDIR"${R1} \
     $R1
```