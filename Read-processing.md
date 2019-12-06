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