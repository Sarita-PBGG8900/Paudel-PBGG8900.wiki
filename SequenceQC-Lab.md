```
/scratch/sp66927/lab/SRR7774156
```

# 1. Run multiqc on last weeks data.
```
mkdir mutltiQC
mv SRR7774156_1_fastqc.html SRR7774156_2_fastqc.html mutltiQC
cd mutltiQC
module load 
ml MultiQC/1.28-foss-2024a
multiqc .
```
The above command did not work for me, so I again moved the two HTML files in original directory `SRR7774156` and ran the `multiqc .` and obtained the multiQC report.
```
multiqc .
```



# 2. Export the multiqc report to your local computer.
```
scp sp66927@txfer.gacrc.uga.edu:/scratch/sp66927/lab/SRR7774156/SRR7774156_2_fastqc.html / .
```

# 3. Download the data for genome assembly from the following link:[NCBI Link](https://www.ncbi.nlm.nih.gov/sra/?term=SRP511807)

```
nano rose.txt
nano download_script.sh
```
```
SRX24805347
SRX24803190
SRX24803145
```

```
#!/bin/bash
#SBATCH --job-name=SRA
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=SRA.%j.out
#SBATCH --error=SRA.%j.err

ml SRA-Toolkit/3.2.0-gompi-2024a 
prefetch --option-file rose.txt 
```


# 4. Run QC analysis on the files to generate the report.