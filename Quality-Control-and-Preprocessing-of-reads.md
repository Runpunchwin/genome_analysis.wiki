# Introduction
When working with reads we need to check the quality of them using FastQC, which outputs a HTML-report. This is an important step since the quality may differ between the reads. If some reads with suboptimal quality are present in the dataset, it might lead to bad results. FastQC will generate a report that gives an easy way to check if there are any issues with the reads that might need a solution before continuing. If something is wrong certain reads might need to be removed before performing the next analysis. This can be performed both before and after the preprocessing of the reads. Since this project is working with reads from Illumina, it will be necessary to remove adapters by trimming the data using Trimmomatic. This will remove the mentioned adapters and make sure the data are preprocessed for the next step. Normally this would have been performed on the DNA data as well, however this is not necessary in this project since our DNA data is already trimmed.
# Method
First a Quality Control (QC) of the raw reads were performed using FastQC according to the script "01_QC_reads.sh". Next the untrimmed RNA-reads were trimmed using trimmomatic and the script "02_trimming.sh". A QC was then performed on the now trimmed RNA-reads in the same way as before, but using "01_2_QC_reads_trimmed.sh". Finally the output from the QCs were summarised by using MultiQC and the script "01_3_multiQC.sh". This grouped all QCs of DNA in one output and all QCs of RNA in another. 
# Result

# Discussion
## Questions about the QC of reads
What is the structure of a FASTQ file?
How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
How is the quality of your data?
What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?
## Questions about the preprocessing of data
How many reads have been discarded after trimming? 
How can this affect your future analyses and results? 
How is the quality of your data after trimming? 
What do the LEADING, TRAILING and SLIDINGWINDOW options do? 
