Commands
# Change into your scratch directory
```
cd  /scratch/sp66927
```

# Create a new directory named "Commandline_Lab"
```
mkdir Commandline_Lab
``` 
# Change into the directory you just created
```
cd Commandline_Lab
```
# Check the contents of the directory
```
pwd
ls -l
```
# Make a text file named "Text_1.txt" and write "Welcome to Emerging Topics Spring 2026" into it.
```
nano Text_1.txt
```
# Save the file.
```
Ctr + x
Yes
Return
```
# Export the file from the Teaching Cluster to your Local computer. Open another terminal and change the directory to the local computer where you want to copy the file.
```
cd /desktop/PBGG8900
```
```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/Commandline_Lab/Myfile_1.txt .
```

# Delete the file "Myfile_1.txt".
```
rm Myfile_1.txt
```
# Import the file "Myfile_1.txt" from local to Sphinx. Run the `scp` command in terminal in your local computer

```
scp ./Myfile_1.txt sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/Commandline_Lab
```
```
ls -l
```
# Download the data onto your computer.
```
cp /work/pbgg8900/instructor_data/mgGenes.txt .
```
# Import the file to the current working directory.

# Give read write and execute permission to the file.
```
chmod 777 mgGenes.tx
```
# Peek into the file named "mgGenes.txt".
```
less mgGenes.txt
more mgGenes.txt
```
# Count the number of genes in the file "mgGenes.txt".
```
grep -c "MG" mgGenes.txt
```
```
grep "MG" mgGenes.txt | wc -l
```
# List the first 10 and last 10 lines of file "mgGenes.txt".
```
head -n 10 mgGenes.txt
tail -n 10 mgGenes.txt
```

# Count the no. of genes on positive strand in "mgGenes.txt".
```
grep "+" mgGenes.txt | wc -l
grep -c "+" mgGenes.txt
```
# Count the no. of genes on negative strand in "mgGenes.txt".
```
grep "-" mgGenes.txt | wc -l
grep -c "-" mgGenes.txt
```

# Compare it to the number of genes.
# Extract the "+" genes excluding the gene names into new file "Plus_genes.txt"
```
grep -c "+" mgGenes.txt > plus.txt
```

# Extract the "-" genes excluding the gene names into a new file "Minus_genes.txt".
```
grep -c "-" mgGenes.txt > minus.txt
```
# Count the number of genes again in both the files.

# Extract line 250 from the file "mgGenes.txt".
```
sed -n "250p" mgGenes.txt
```
# Go to your home directory and Exit.
```
cd -
```










