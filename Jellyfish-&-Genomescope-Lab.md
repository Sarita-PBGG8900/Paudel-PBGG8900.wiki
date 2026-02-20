```
cd /scratch/sp66927
mkdir LongQC
mkdir Jellyfish
/scratch/sp66927/lab
```
2. Get into interactive mode
```
interact -c 4 --mem=40g
```
3. Copy the subset datasets from the instructor's folder.
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/subset_SRR29286022.fastq .
```


* Pacbio subset data from Genome_Assembly_Data folder

```
singularity exec /apps/singularity-images/longqc_1.2.1.sif longQC.py \
                                          sampleqc \ 
                                          -x pb-sequel \
                                          -o longqc_output \
                                          subset_SRR29286022.fastq
```
From chatgpt that works for me (either interactive mode or batch job) no other option
```
singularity exec /apps/singularity-images/longqc_1.2.1.sif longQC.py \
sampleqc \
-x pb-sequel \
-o longqc_output \
subset_SRR29286022.fastq
```

* Jellyfish datasets from Jellyfish folder

```
ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```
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

Run longqc on subset Pacbio dataset

Run Jellyfish on the subset illumina dataset

Export the .histo file onto your local computer.

```
cd /Desktop/PBGG8900
```

```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/SRR7774156/SRR7774156_2_fastqc.html / .
```
