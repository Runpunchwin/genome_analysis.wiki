# 1. Introduction
Due to excess nutrients from agriculture that results in an overgrowth of algae, there is an increase in decomposition in many waters. This results in many “dead zones”, or hypoxia, which means that it is a zone with a reduced oxygen level in the water  ([oceanservice.noaa.gov, retrieved 30/3-20](https://oceanservice.noaa.gov/facts/deadzone.html)). This is one of the reasons behind that these zones have increased in both size and number. Since these dead zones are becoming more common there are important to understand what roles the bacteria living there have. There have been some studies performed on this, but most of them have been looking at zones in deepwater regions. Thrash et al performed a study on the shallow coastal waters ([Thrash et al. 2017](https://mbio.asm.org/content/8/5/e01017-17)). However, it is important that a study is reproducible, which is why this project also will be looking into the metagenomics of the coastal dead zone of the Northern Gulf of Mexico using a subset of their data. 
# 2. Aim
The aim of this project is to find the metabolic roles of groups of bacteria found in the dead zone of the Gulf of Mexico in the same way as Thrash et al (2017). This includes constructing genomes to determine what organisms are present, and to look at functionality of these species. The project also aims at reproducing results of the study performed by Thrash et al (2017) from where the data is retrieved. 
# 3. Data
The raw data used for this project is a subset of Illumina reads from the metagenome in the Northern Gulf of Mexico “Dead Zone” from Thrash et al (2017). In this subset the DNA reads have already been trimmed to save time. The original study sequenced both RNA and DNA separately, which results in metagenomic DNA and metatranscriptomic RNA. All this is saved in a fastq-file. Some biological data such as oxygen levels might also be used. This project will work mainly using fasta- and fastq-files. All data will be saved in a public repository on GitHub. The repository will be organised such that the data are separated from the code. All files will also have an informative name, and be saved in a folder corresponding to the step they are connected with. Files that are too large to handle, like many of the fastq-files, will be compressed. 
# 4. Method
The planned steps for this project is summarized below. However, the softwares used and the number of 
The first step is to check the quality of the reads using FastQC, which outputs a HTML-report.  The RNA data then needs to be trimmed using Trimmomatic. Next step is to perform a metagenome assembly of the Illumina reads. This will result in contigs based on the reads. The software used to perform the metagenomic assembly is Megahit. After this binning will be performed using Metabat. This will result in genomes based on the contigs received. Outputs from both these steps will need to be quality checked. The quality of the metagenomic assembly is checked using metaQuast, and the quality of the binning is checked using both Quast and checkM. After this a functional annotation will be performed using Prokka. The next step is to perform a basic phylogenetic placement of bins using PhyloPhlan. As a last step in the basic analyses, an analysis of activity of the different bins is performed using the software BWA and HTSeq. 

My goal is to finish these basic analysis relatively early so that I can perform some extra analyses. The analyses I will look into if time allows is: 
* Abundance of different organisms/bins.
* Refine taxonomic ID of assembled genomes.
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chosen gene groups (e.g. respiratory genes or genes
involved in carbohydrate metabolism).
* Comparisons across bins (pathways, expression certain genes groups, etc).
* Comparative genomics of bins
* Ortholog gene clustering of bins

_**Table 1:** All analyses that will be performed during this project. Also lists which softwares will be used and how much time they will require to run._
|Analysis|Software|Running time|Data in|Data out|
|-|-|-|-|-|
|Quality control of reads|FastQC|~15 minutes|fastq|HTML report|
|Preprocessing of RNA reads (trimming)|Trimmomatic|~15 minutes|||
|Metagenome assembly|Megahit|~6 hours (using 2 cores)|fastq|fasta|
|Quality control of assembly|MetaQuast|~45 minutes|fasta|Quality report|
|Binning|Metabat|<30 minutes (using 2 cores)|fasta|fasta|
|Quality control of binning|CheckM & MetaQuast|2 hours + 45 minutes|fasta|Quality report|
|Functional annotation|Prokka|~1 hour (using 2 cores)|fasta|Annotations in GFF3 format|
|Basic phylogenetic placement of bins|PhyloPhlan|~6 hours (using 2 cores)|genome file + mutifasta|Newick tree file + PhyloXML file|
|Analysis of activity|BWA & HTSeq|~4-6 hours (using 2 cores)|fasta/fastq & SAM|SAM & Result files|

# 5. Time Management
The project has approximately two months at disposal. The absolute deadlines that should be met can be seen below. However, since I plan on performing some extra analyses and in order to be prepared for unexpected errors, I aim to finish these milestones at least one week earlier than these deadlines. 

_**Table 2:** Absolute deadlines for different parts of the project._
|Objective|Deadline|
|:---|---|
|Project plan|30/3|
|Assembly|17/4|
|Binning|23/4|
|Bin quality assessment + annotation|29/4|
|RNA Mapping|5/5|
|Phylogeny|8/5|

As mentioned in table 1 the different steps require different amounts of time. The main bottlenecks are the metagenomic assembly, the basic phylogenetic placement of bins and the mapping in the analysis of activity. However, none of these should take an unreasonable time to finish. Meaning that as long as they are started a few days before my own deadline, they should have time to finish such that I have time to look at the output. Most softwares will be run through UPPMAX, meaning that it might take time to gain access if they are performed outside of lab hours. 