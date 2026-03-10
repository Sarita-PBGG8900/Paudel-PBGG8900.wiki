codes 

```
/scratch/sp66927/lab/cherokee
```
```
mkdir Raw_Data
mkdir Analysis
mkdir Results
```
```
/scratch/sp66927/lab/cherokee/Raw_Data
```
```
cd Raw_Data
```

```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/subset_SRR29286022.fastq .

```

```
ln -s /scratch/sp66927/lab/rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq .
```
```
unlink subset_SRR29286022.fastq
```

```
#!/bin/bash
#SBATCH --job-name=hifiasm         # Job name
#SBATCH --partition=batch             # Partition (queue) name
#SBATCH --ntasks=1                    # Run on a single CPU
#SBATCH --mem=40gb                     # Job memory request
#SBATCH --time=02:00:00               # Time limit hrs:min:sec
#SBATCH --output=hifiasm.%j.out    # Standard output log
#SBATCH --error=hifiasm.%j.err     # Standard error log

#SBATCH --mail-type=END,FAIL          # Mail events (NONE, BEGIN, END, FAIL, AL>
#SBATCH --mail-user=sp66927@uga.edu  # Where to send mail (change username@uga.>

 
ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m subset_SRR29286022.fastq
```
Convert .gfa files to fasta only copying ...here we used only primary contig not hap1 and hap2.,, 

With Hi-C Data
```
ln -s /scratch/sp66927/lab/rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_*.fastq .
```
```
/scratch/sp66927/lab/rose_genome_assembly/Analysis/02_Hifiasm_with_Hic
```

```
/scratch/sp66927/lab/rose_genome_assembly/Analysis/02_Hifiasm_with_Hic
```
