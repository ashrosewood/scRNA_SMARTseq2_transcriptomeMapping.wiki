# Set up new experiment

## fastq files 
`mkdir -p samples/raw`

## link your files while changing the name

```
ls -1 /home/groups/CEDAR/archive/seq/woodfin/HM_data/LIB200120MW/reads/LIB200120MW/LIB*gz | while read line; do
    New=`basename ${line} | sed 's/LIB200120MW_//g;s/_S[0-9]*_L001//g;s/_001//g'` 
    ln -s $line samples/raw/$New 
done 

LIB200120MW_Sample_C_193_C_H12_S192_L001_R2_001.fastq.gz becomes
Sample_C_193_C_H12_R2.fastq.gz
```