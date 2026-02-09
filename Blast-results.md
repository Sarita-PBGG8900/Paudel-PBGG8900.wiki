Codes used for blast 
working directory 
```
/scratch/sp66927/lab/commandline_2
```
6. Download the Zebrafish protein sequences.

```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
```
Unzip/Decompress the file
```
gunzip zebrafish.1.protein.faa.gz
```
Make read, write, and execute
```
chmod 777 zebrafish.1.protein.faa
```

Copy the "mgProteome.fasta" peptide sequence for comparison
```
cp /work/pbgg8900/instructor_data/mgProteome.fasta .
```
Make read, write, and execute
```
chmod 777 mgProteome.fasta
```
loading the blast program
```
module avail blast
module load BLAST+/2.16.0-gompi-2024a
```

make database for `zebrafish.1.protein.faa`
```
makeblastdb -in zebrafish_proteins.fasta -dbtype prot -out zebrafishDB -parse_seqids
```
```
chmod 777 zebrafishDB.*
```
8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.
```
blastp -query mgProteome.fasta -db zebrafishDB -out mg_vs_zebrafish.tsv -outfmt 6
```