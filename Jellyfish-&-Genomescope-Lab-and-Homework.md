# Codes used for Jellyfish and Genomescope Lab

## Working Directory
## 1. Make 2 new folders named: LongQC and Jellyfish
```
cd /scratch/sp66927
mkdir LongQC
mkdir Jellyfish
/scratch/sp66927/lab
```
## 2. Get into interactive mode (Use an interactive node for batch script analyses, and exit once finished. For LongQC, work in an interactive node, while Jellyfish can be run without one.)
```
interact -c 4 --mem=40g
```
## 3. Copy the subset datasets from the instructor's folder.

```
cd LongQC
```

```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/subset_SRR29286022.fastq .
```
## Run longqc on subset Pacbio dataset

###  Pacbio subset data from Genome_Assembly_Data folder (Run in interactive node)

```
singularity exec /apps/singularity-images/longqc_1.2.1.sif longQC.py sampleqc -x pb-sequel -o longqc_output subset_SRR29286022.fastq
```

### From ChatGPT, I have copied the following commands that work for me for the PacBio subset. You can use either interactive mode or batch job to complete the PacBio task.

```
singularity exec /apps/singularity-images/longqc_1.2.1.sif longQC.py \
sampleqc \
-x pb-sequel \
-o longqc_output \
subset_SRR29286022.fastq
```

### Export the `web_summary.html` file onto your local computer and navigate the report.

```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/LongQC/longqc_output/web_summary.html / .
```

## Run Jellyfish on the subset Illumina dataset

### Jellyfish datasets from the Jellyfish folder 
```
cd jellyfish
nano jelly_fish.sh
```
## ## Copy the subset datasets from the instructor's folder.

```
cp /work/pbgg8900/instructor_data/Jellyfish/subset_SRR29286067_1.fastq .
cp /work/pbgg8900/instructor_data/Jellyfish/subset_SRR29286067_2.fastq .
```
### Codes to be in batch script
```
ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```
### Batch job
```
#!/bin/bash
#SBATCH --job-name=Jelly_fish
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=Jelly_fish.%j.out
#SBATCH --error=Jelly_fish.%j.err

cd /scratch/sp66927/lab/Jellyfish
ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```

### Export the `.histo` file onto your local computer `/Desktop/PBGG8900`.

```
cd /Desktop/PBGG8900
```
```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/Jellyfish/reads.histo / . 
```
### Navigate to [Genomescope](http://genomescope.org/)

# Homework

## Run Genomescope on Illumina data of Cherokee Rose
```
Path to dataset
/work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data
```
```
/scratch/sp66927/lab
mkdir cherokee
/scratch/sp66927/lab/cherokee
nano copy_data.sh
sbatch copy_data.sh
sq --me
```

## Batch script for copy

```
#!/bin/bash
#SBATCH --job-name=cherokee_cp
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=cherokee_cp.%j.out
#SBATCH --error=cherokee_cp.%j.err

cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/* /scratch/sp66927/lab/cherokee/

echo "Copy completed successfully."
```
To check the copy 

```
ls -l
```
## Two fastq files copied in `cherokee` directory

```
SRR29286067.sra
SRR29286067_1.fastq
SRR29286067_2.fastq
```

## Run Jellyfish on the subset Illumina dataset
```
nano cherokee_illumina.sh
sbatch nano cherokee_illumina.sh
sq --me
```

```
#!/bin/bash
#SBATCH --job-name=cherokee_illumina
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=cherokee_illumina.%j.out
#SBATCH --error=cherokee_illumina.%j.err

cd /scratch/sp66927/lab/cherokee
ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > cherokee_illumina.histo
```
### Export the `cherokee.histo` file onto your local computer `/Desktop/PBGG8900`.

```
cd /Desktop/PBGG8900
```

```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/cherokee/cherokee_illumina.histo / . 
```
### Navigate to [Genomescope](http://genomescope.org/)

(http://genomescope.org/analysis.php?code=fCO7hHuuVQRpBdc2a9uY)
