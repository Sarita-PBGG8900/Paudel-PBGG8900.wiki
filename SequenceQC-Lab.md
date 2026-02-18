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



# 2. Export the multiqc report to your local computer.


# 3. Download the data for genome assembly from the following link:[NCBI Link](https://www.ncbi.nlm.nih.gov/sra/?term=SRP511807)

```
nano rose.txt
nano download_script.sh
```



# 4. Run QC analysis on the files to generate the report.