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
## `Hifiasm_output.hic.p_ctg.stats.txt`
```
A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.2966  0.2013  0.2021  0.2999  0.0000  0.0000  0.0000  0.4034  0.0374

Main genome scaffold total:             19
Main genome contig total:               19
Main genome scaffold sequence total:    1.192 Mb
Main genome contig sequence total:      1.192 Mb        0.000% gap
Main genome scaffold N/L50:             5/63.808 Kbp
Main genome contig N/L50:               5/63.808 Kbp
Main genome scaffold N/L90:             16/35.65 Kbp
Main genome contig N/L90:               16/35.65 Kbp
Max scaffold length:                    299.379 Kbp
Max contig length:                      299.379 Kbp
Number of scaffolds > 50 KB:            7
% main genome in scaffolds > 50 KB:     61.73%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig  
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                     19              19       1,192,259       1,192,259   100.00%
 25 Kbp                     19              19       1,192,259       1,192,259   100.00%
 50 Kbp                      7               7         736,014         736,014   100.00%
100 Kbp                      2               2         432,666         432,666   100.00%
250 Kbp                      1               1         299,379         299,379   100.00%

```
## `Hifiasm_output.hic.hap1.p_ctg.stats.txt`

```
A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.2995  0.2005  0.1985  0.3014  0.0000  0.0000  0.0000  0.3990  0.0314

Main genome scaffold total:             29
Main genome contig total:               29
Main genome scaffold sequence total:    1.649 Mb
Main genome contig sequence total:      1.649 Mb        0.000% gap
Main genome scaffold N/L50:             9/56.192 Kbp
Main genome contig N/L50:               9/56.192 Kbp
Main genome scaffold N/L90:             24/35.992 Kbp
Main genome contig N/L90:               24/35.992 Kbp
Max scaffold length:                    299.379 Kbp
Max contig length:                      299.379 Kbp
Number of scaffolds > 50 KB:            9
% main genome in scaffolds > 50 KB:     51.83%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig  
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                     29              29       1,649,276       1,649,276   100.00%
 25 Kbp                     29              29       1,649,276       1,649,276   100.00%
 50 Kbp                      9               9         854,859         854,859   100.00%
100 Kbp                      2               2         432,666         432,666   100.00%
250 Kbp                      1               1         299,379         299,379   100.00%

```
## `Hifiasm_output.hic.hap2.p_ctg.fasta`
```
A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.2898  0.2100  0.2113  0.2888  0.0000  0.0000  0.0000  0.4214  0.0526

Main genome scaffold total:             10
Main genome contig total:               10
Main genome scaffold sequence total:    0.754 Mb
Main genome contig sequence total:      0.754 Mb        0.000% gap
Main genome scaffold N/L50:             2/133.287 Kbp
Main genome contig N/L50:               2/133.287 Kbp
Main genome scaffold N/L90:             8/35.916 Kbp
Main genome contig N/L90:               8/35.916 Kbp
Max scaffold length:                    299.379 Kbp
Max contig length:                      299.379 Kbp
Number of scaffolds > 50 KB:            4
% main genome in scaffolds > 50 KB:     71.73%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig  
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                     10              10         754,262         754,262   100.00%
 25 Kbp                     10              10         754,262         754,262   100.00%
 50 Kbp                      4               4         541,038         541,038   100.00%
100 Kbp                      2               2         432,666         432,666   100.00%
250 Kbp                      1               1         299,379         299,379   100.00%
```
## From the class-work (Working with Juicer) 

## Copy `inter.hic`  and `collisions_nodups.txt` to local computer from teaching cluster to view in the `Juicer`

```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/rose_genome_assembly/Analysis/03_Jucier/aligned/inter.hic .
```
```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/rose_genome_assembly/Analysis/03_Jucier/aligned/collisions_nodups.txt .
```


```
cp /scratch/sp66927/lab/rose_genome_assembly/Analysis/04_juicer_phased/primary/references/Hifiasm_output.hic.hap1.p_ctg.fasta .
cp /scratch/sp66927/lab/rose_genome_assembly/Analysis/04_juicer_phased/primary/references/Hifiasm_output.hic.hap2.p_ctg.fasta .

cd primary
cd references
/scratch/sp66927/lab/rose_genome_assembly/Analysis/04_juicer_phased/primary/references

ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.hic.hap1.p_ctg.fasta 
bwa index Hifiasm_output.hic.hap2.p_ctg.fasta 


cd restriction_sites
/scratch/sp66927/lab/rose_genome_assembly/Analysis/04_juicer_phased/primary/references

ml Python/3.12.3-GCCcore-13.3.0

# for hap1

python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.hic.hap1.p_ctg ../references/Hifiasm_output.hic.hap1.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.hic.hap1.p_ctg_DpnII.txt > Hifiasm_output.hic.hap1.p_ctg_DpnII.chrom.sizes

# for hap2
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.hic.hap2.p_ctg ../references/Hifiasm_output.hic.hap2.p_ctg.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.hic.hap2.p_ctg_DpnII.txt > Hifiasm_output.hic.hap2.p_ctg_DpnII.chrom.sizes
```

