## Codes 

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

### With Hi-C Data
```
/scratch/sp66927/lab/rose_genome_assembly/Analysis/02_Hifiasm_with_Hic
```

```
ln -s /scratch/sp66927/lab/rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq

ln -s /scratch/sp66927/lab/rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq

ln -s /scratch/sp66927/lab/rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_*.fastq .
```
```
/scratch/sp66927/lab/rose_genome_assembly/Analysis/02_Hifiasm_with_Hic
```
```
/scratch/sp66927/lab/rose_genome_assembly/Analysis/02_Hifiasm_with_Hic
```
```
ln -s /scratch/sp66927/lab/rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq .


```


## Script with HiC Data
```
#!/bin/bash
#SBATCH --job-name=hifiasm_HiC         # Job name
#SBATCH --partition=batch             # Partition (queue) name
#SBATCH --ntasks=1                    # Run on a single CPU
#SBATCH --mem=40gb                     # Job memory request
#SBATCH --time=02:00:00               # Time limit hrs:min:sec
#SBATCH --output=hifiasm_HiC.%j.out    # Standard output log
#SBATCH --error=hifiasm_HiC.%j.err     # Standard error log

#SBATCH --mail-type=END,FAIL          # Mail events (NONE, BEGIN, END, FAIL, AL>
#SBATCH --mail-user=sp66927@uga.edu  # Where to send mail (change username@uga.>

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m --h1 subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq
```

```
ml BBMap/39.19-GCC-13.3.0

awk '/^S/{print ">"$2"\n"$3}' Hifiasm_output.hic.p_ctg.gfa > Hifiasm_output.hic.p_ctg.fasta

awk '/^S/{print ">"$2"\n"$3}' Hifiasm_output.hic.hap1.p_ctg.gfa >Hifiasm_output.hic.hap1.p_ctg.fasta

awk '/^S/{print ">"$2"\n"$3}' Hifiasm_output.hic.hap2.p_ctg.gfa > Hifiasm_output.hic.hap2.p_ctg.fasta
```

```
Hifiasm_output.hic.p_ctg.fasta
Hifiasm_output.hic.hap1.p_ctg.fasta
Hifiasm_output.hic.hap2.p_ctg.fasta
````
```
/scratch/sp66927/lab/rose_genome_assembly/Results/02_Hifiasm_Results
```
```
Hifiasm_output.hic.p_ctg.stats.txt
Hifiasm_output.hic.hap1.p_ctg.stats.txt
Hifiasm_output.hic.hap2.p_ctg.stats.txt
```