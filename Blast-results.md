## Codes used for blast 
#### Notes: I used `ChatGPT` for some code.

### Working directory 
```
/scratch/sp66927/lab/commandline_2
```
## 5. Download the Zebrafish protein sequences.

```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
```
### Unzip/Decompress the file
```
gunzip zebrafish.1.protein.faa.gz
```
### Make read, write, and execute
```
chmod 777 zebrafish.1.protein.faa
```
### Copy the "mgProteome.fasta" peptide sequence for comparison
```
cp /work/pbgg8900/instructor_data/mgProteome.fasta .
```
### Make read, write, and execute
```
chmod 777 mgProteome.fasta
```
## 6. Loading the blast program
```
module avail blast
module load BLAST+/2.16.0-gompi-2024a
```
## 7. Make a database for `zebrafish.1.protein.faa`
```
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafishDB -parse_seqids
```
## 8. Run `BLAST` to compare the "mgProteome.fasta" peptide sequence to the Zebrafish database.
```
blastp -query mgProteome.fasta -db zebrafishDB -out mg_vs_zebrafish.tsv -outfmt 6
```
## 9. Discuss the results 

### I only counted how many hits are in the output file using `BLAST`

### Count how many hits are in the output file from `BLAST` 
```
head mg_vs_zebrafish.tsv
wc -l mg_vs_zebrafish.tsv
```
#### Output: 11611

## 10. Run the commands in "Diamond"
```
wget http://github.com/bbuchfink/diamond/releases/download/v2.1.21/diamond-linux64.tar.gz
tar xzf diamond-linux64.tar.gz
./diamond makedb --in zebrafish.1.protein.faa -d reference
./diamond blastp -q mgProteome.fasta -d reference -o results.tsv -f 6
```
Reported 699 pairwise alignments, 699 HSPs. 121 queries aligned.

### Count how many hits are in the output file `results.tsv` from `DIAMOND`
```
head results.tsv
wc -l results.tsv
```
#### Output: 699

### Count high-density matches greater than or equal to 50 % using `DIAMOND` vs `BLAST`

```
awk '$3 >= 50' results.tsv > diamond_high_identity.tsv
wc -l diamond_high_identity.tsv 
```
```
awk '$3 >= 50' results.tsv > blast_high_identity.tsv
wc -l blast_high_identity.tsv 
```
#### Output: 269 high-density matches (greater than or equal to 50 % ) using `BLAST` software, while only 23 matches using `DIAMOND`. I observed more matches in `Blast`. It took me longer than expected to receive the results from `BLAST' than 'DIAMOND`.

#### The commands for `BLAST` and `DIAMOND` were also written in shell scripts named `blast.sh` and `diamond.sh`, located in the directory `/scratch/sp66927/lab/commandline_2`.

```
#!/bin/bash
#SBATCH --job-name=BLAST
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=BLAST+.%j.out
#SBATCH --error=BLAST+.%j.err

cd /scratch/sp66927/lab/commandline_2
module load BLAST+/2.16.0-gompi-2024a
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebrafishDB -parse_se>

blastp -query mgProteome.fasta -db zebrafishDB -out mg_vs_zebrafish.tsv -outfmt>
wc -l mg_vs_zebrafish.tsv
awk '$3 >= 50' results.tsv > blast_high_identity.tsv
wc -l blast_high_identity.tsv 
```
```
sbatch  blast.sh
```
#### BLAST+.2614.out (output file)
```
#SBATCH --partition=batch             # Partition (queue) name
#SBATCH --mail-type=END,FAIL          # Mail events (NONE, BEGIN, END, FAIL, AL>
#SBATCH --mail-user=sp66927@uga.edu  # Where to send mail       
#SBATCH --ntasks=1                    # Run on a single CPU
#SBATCH --mem=10gb                     # Job memory request
#SBATCH --time=02:00:00               # Time limit hrs:min:sec
#SBATCH --output=%x.%j.out            # Standard output log
#SBATCH --error=%x.%j.err             # Standard error log

cd /scratch/sp66927/lab/commandline_2
module avail diamond
module load DIAMOND/2.1.15-GCC-13.3.0 (D) 

./diamond makedb --in zebrafish.1.protein.faa -d reference
./diamond blastp -q mgProteome.fasta -d reference -o results.tsv -f 6

wc -l results.tsv
awk '$3 >= 50' results.tsv > diamond_high_identity.tsv
wc -l diamond_high_identity.tsv 
```
```
sbatch diamond.sh
```

