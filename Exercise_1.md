### Codes used for `Exercise_1`

### Log on to the `GACRC`
```
ssh sp66927@teach.gacrc.uga.edu
``` 
### Create a new directory `Exercise_1` in the teaching cluster `/scratch/sp66927`  
```
mkdir Exercise_1
```
### Change the directory to `Exercise_1`
```
cd Exercise_1
```
### Download fasta files to the local computer and transfer to the teaching cluster in the `/scratch/sp66927/Exercise_1` directory using the local terminal  
```
scp ./Fasta_1.txt.txt [sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/Exercise_1](mailto:sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/Exercise_1)

scp ./Fasta_2.txt.txt [sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/Exercise_1](mailto:sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/Exercise_1)
```
#### One-line command to count the sequences in fasta files 

```
grep -c ">" Fasta_1.txt.txt 

grep -c ">" Fasta_2.txt.txt 

```
#### 11 sequences and 4 sequences in `Fasta_1.txt.txt` and `Fasta_2.txt.txt` respectively.

### Create a nano script to count the number of fasta sequences in the files: `script.sh`
```
nano script.sh
```
```
#!/bin/bash

# Loop through all .txt files
for file in *.txt
do
    if [ -f "$file" ]; then
        count=$(grep -c "^>" "$file")
        echo "$file : $count sequences"
    fi
done
```
#### Note: The above script for the shell was copied from `ChatGPT`.

### Run the script: `bash script.sh`
```
bash script.sh
```
#### Output 
##### Fasta_1.txt.txt : 11 sequences
##### Fasta_2.txt.txt : 4 sequences



