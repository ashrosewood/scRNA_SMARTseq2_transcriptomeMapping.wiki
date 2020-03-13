Setup a new project
---
### set up directories 
```
git clone https://github.com/ashrosewood/scNMT_transcriptomeMapping.git
cd scNMT_transcriptomeMapping
mkdir -p samples/raw
```
### link your files while changing the name
```
ls -1 /home/groups/CEDAR/archive/seq/woodfin/HM_data/LIB200120MW/reads/LIB200120MW/LIB*gz | while read line; do
    New=`basename ${line} | sed 's/LIB200120MW_//g;s/_S[0-9]*_L001//g;s/_001.fastq.gz/.fq.gz/g'` 
    ln -s $line samples/raw/$New 
done 
```

In this example 
```
LIB200120MW_Sample_C_193_C_H12_S192_L001_R2_001.fastq.gz
```
becomes
```
Sample_C_193_C_H12_R2.fq.gz`
```
Fastq files must end in `_R1.fq.gz` and `_R2.fq.gz`

### Adjust the omic_config.yaml
Change the project name and set all options for Seurat. 

### Setup directory and start the workflow
Running snakemake with unlock, initially it will create all the output directories and check for errors. 
```
snakemake --unlock 
snakemake -np --verbose
sbatch submit_snakemake.sh 
```

# Output details 
Trimming
--------
Pipeline uses TrimGalore to trim the samples as well as run fastQC on the reads. Outputs gzipped trimmed FASTQs, a trimming report, and fastqc reports. 

You can pass specific adapters for Trim Galore

Fastqscreen
-----------
Pipeline runs FastQ screen on the trimmed reads and produces even more QC reports.

You will need a valid path on the config file for the pre-built genome indexes

HiSat2
------
Must provide path to hisat2 executable 