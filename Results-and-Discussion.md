# Introduction
### All our findings and analyses were based on the paper:
### Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone” by J. Cameron Thrash et al (2017)
We performed this study in order to enhance our knowledge of the active microbial community in the Northern Gulf of Mexico (nGOM) by detailing the metabolic potential and gene expression activity for uncultivated lineages across different low DO sites. The goal of the study was to shed light on how uncultivated bacterioplankton lineages function metabolically in the nGOM dead zone1.
As stated in the paper, water samples were taken from six different locations and filtered with a peristaltic pump. Two of them show oxic dissolved oxygen concentrations, whereas the other two show hypoxic dissolved oxygen concentrations. After filtering, DNA and RNA were extracted and sequenced separately with Illumina HiSeq 2000 Sequencing Systems generating 100 bp, paired-end reads.
In this report, I will present my results for the following analyses:
•	Reads quality check
•	Preprocessing; Trimming of RNA reads
•	Metagenome assembly and evaluation
•	Binning and evaluation
•	Functional annotation
•	Phylogenetic placement of bins.
•	Analysis of activity (expression level & differential expression) of the different bins
________________________________________
# Reads Preprocessing and Quality Check
Quality Check
It is not advisable to use the raw data as the quality of the reads may not be perfect, as such we were provided with already trimmed reads to run analyses
As we know, as it is recommended to evaluate the quality of our data before we begin. This is by the use of data tools e.g. Fast QC. In this case we used the FastQC software to check the quality of DNA and RNA reads (even though the DNA reads is already trimmed and RNA is not). 
This was done by running the below command:

`fastqc SRR4342137.1.fastq.gz SRR4342137.2.fastq.gz SRR4342139.1.fastq.gz SRR4342139.2.fastq.gz`

### RNA untrimmed data				
![image](https://github.com/maridada/Genome-Analysis-2023/assets/128643923/a7c3ffef-999c-4aed-a1b0-75bb74c80e9e)

### DNA trimmed data
![image](https://github.com/maridada/Genome-Analysis-2023/assets/128643923/28cac8d1-3548-41ba-a9e7-c4ab2d9aaaaa)
 
    
Not only are the reads in the trimmed DNA data more dense with smaller confidence intervals, all the reads are captured in the green zone, unlike the untrimmed RNA

# Preprocessing: Trimming of RNA Data

We utilized a program called Trimmomatic to enhance the quality of our RNA reads. Single-end or paired-end Illumina reads are used as input by Trimmomatic, which generates trimmed data with higher quality ratings as output. We used Trimmomatic's pair-end mode since Illumina HiSeq produced readings in our situation that were paired-end. This mode takes two files as input and outputs four files—two for the "paired" output and two for the "unpaired" output. After trimming our RNA samples, the data definitely looks better. 
 
### RNA trimmed:
![image](https://github.com/maridada/Genome-Analysis-2023/assets/128643923/9a543762-57d3-490a-959a-7335d058003b)

   

# Metagenome assembly and Evaluation
Metagenome assembly is the process of reconstructing genomes from metagenomic sequencing data. Individual DNA sequences are pieced together to create genes or organisms. An assembler uses reads in order to create contigs, contigs to create scaffolds and finally scaffolds to produce the reconstructed sequence. We used Megahit with the below command, using the trimmed RNA paired sequences as the input files and the below parameters:
megahit --kmin-1pass --k-list 59,79,99 -1 SRR4342129_1.paired.trimmed.fastq.gz -2 SRR4342129_2.paired.trimmed.fastq.gz -t 4 -o SRR4342129_megahit_out
The output was a final.contigs.fa file which was used as the input file in Metaquast. Metaquast was used to evaluate the assembly process, by comparing assemblies based on alignments to close references and produces reports and plots with the below code and results:
`metaquast.py -t 4 /home/mariada/genome_analysis/DNA_trim/03_megahit/SRR4342129_megahit_out/final.contigs.fa -o /home/mariada/genome_analysis/DNA_trim/07_metaquast/129_mq`

![image](https://github.com/maridada/Genome-Analysis-2023/assets/128643923/05ac2001-60c0-4db4-b152-767c66ea03d6)


 
However, there are a few observations that can be made:
Misassemblies: The assembly has 10 misassemblies, all of which are categorized as interspecies translocations. This suggests that there are structural errors or rearrangements between contigs from different species or organisms in the sample.
Misassembled contigs: Out of the total misassemblies, 7 contigs are identified as misassembled, with a combined length of 4,408 bp. These contigs likely contain errors or inaccuracies in their assembly.
Unaligned contigs: The assembly includes a significant number of unaligned contigs. Specifically, there are 56,498 fully unaligned contigs with a total length of 57,346,382 bp. Additionally, there are 86 partially unaligned contigs with a length of 124,285 bp. These unaligned contigs indicate portions of the assembly that do not align to any reference genomes.
Mismatches and indels: The assembly has 4,916 mismatches and 132 indels. The length of the indels is reported as 220 bp. The number of mismatches per 100 kbp is 4,538.53, and the number of indels per 100 kbp is 121.86. This suggests the presence of errors, variations, or gaps within the assembled sequences.

Statistics without reference: The assembly consists of a total of 56,730 contigs. Among them, 13,703 contigs have a length of at least 1,000 bp, and 7 contigs are longer than 50,000 bp. The largest contig in the assembly is 133,831 bp.

Based on these observations, the assembly appears to have several misassemblies, a significant number of unaligned and potentially misassembled contigs, and relatively high mismatch and indel rates. These factors collectively indicate that the assembly may have limitations and room for improvement.
Genome fraction: The assembled metagenome represents only 0.053% of the combined reference. This suggests that the assembly may be incomplete and has not captured a significant portion of the known genomes in the sample.

Misassemblies: The presence of 10 misassemblies indicates potential structural errors or inaccuracies in the assembly. Misassemblies can impact the accuracy and integrity of the reconstructed sequences.
Mismatches and indels: The high number of mismatches and indels per 100 kbp suggests the presence of errors, variations, or gaps within the assembled sequences. This can affect the overall quality and reliability of the assembly.
Duplication ratio: The duplication ratio of 1.919 suggests the presence of duplications or repetitive regions in the assembly. This may indicate potential artifacts or challenges in accurately resolving repetitive sequences.

# Binning
After assembling reads, we have to distinguish the different organisms that are present in our sample. For this task, we used Metabat, a metagenome binning software which clusters the contigs into genome bins based on sequence composition and coverage across multiple samples. This generated a total of 9 bins for 129 and 22 bins for the 133 genome.
Binning evaluation
The binning evaluation involves getting basic statistics for each bin such as size and GC content, and verifying what each bin represents and how many genomes in each bin; checking if it contains only one genome per bin or if there is a mix of different organisms etc. CheckM, a quality control tool which produces several reports regarding bins or genomes in a sample and calculates the estimated completeness and contamination. You can see the script we executed for binning evaluation HERE

CheckM among others,reported the following:

|    Bin    |       GC       |     GC std    | Genome size | # ambiguous bases | # scaffolds | # contigs | Longest scaffold | Longest contig | N50 (scaffolds) | N50 (contigs) | Mean scaffold length | Mean contig length | Coding density | Translation table | # predicted genes |
|:---------:|:--------------:|:-------------:|:-----------:|:-----------------:|:-----------:|:---------:|:----------------:|:--------------:|:---------------:|:-------------:|:--------------------:|:-----------------:|:--------------:|:-----------------:|:-----------------:|
|  bins_1   | 0.452095123586 | 0.018628055043|   1770707   |         0         |     296     |    296    |      33935       |     33935      |       6921       |      6921     |      5982.118       |      5982.118     |    0.945883    |        11         |       1813        |
|  bins_2   | 0.348166391529 | 0.016057230626|   1680975   |         0         |     296     |    296    |      39184       |     39184      |       6172       |      6172     |      5678.970       |      5678.970     |    0.926923    |        11         |       2208        |
|  bins_3   | 0.542845162260 | 0.018736660689|   1430885   |         0         |      62     |     62    |      133831      |     133831     |      31718       |     31718     |     23078.790       |     23078.790     |    0.937667    |        11         |       1255        |
|  bins_4   | 0.625420638796 | 0.016256224356|    608301   |         0         |     137     |    137    |      11534       |     11534      |       4414       |      4414     |      4440.153       |      4440.153     |    0.949581    |        11         |       712         |
|  bins_5   | 0.448997693387 | 0.014726075767|    841060   |         0         |     187     |    187    |      20558       |     20558      |       4647       |      4647     |      4497.647       |      4497.647     |       -1        |        -1         |        -1         |
|  bins_6   | 0.616550402662 | 0.016333717559|    293298   |         0         |      80     |     80    |       7529       |      7529      |       3768       |      3768     |      3666.225       |      3666.225     |       -1        |        -1         |        -1         |
|  bins_7   | 0.395411599263 | 0.014240224082|    606573   |         0         |     132     |    132    |      26117       |     26117      |       4489       |      4489     |      4595.250       |      4595.250     |       -1        |        -1         |        -1         |
|  bins_8   | 0.320842427927 | 0.026514247782|   3844317   |         0         |     837     |    837    |      54527       |     54527      |       4565       |      4565     |      4592.971       |      4592.971     |       -1        |        -1         |        -1         |
|  bins_9   | 0.620417712438 | 0.022080060561|   1297687   |         0         |     325     |    325    |      15703       |     15703      |       3910       |      3910     |      3992.883       |      3992.883     |       -1        |        -1         |        -1         |


| Sample  | GC      | GC std | Genome size | # ambiguous bases | # scaffolds | # contigs | Longest scaffold | Longest contig | N50 (scaffolds) | N50 (contigs) | Mean scaffold length | Mean contig length | Coding density | Translation table | # predicted genes |
|---------|---------|--------|-------------|-------------------|-------------|-----------|------------------|----------------|------------------|---------------|---------------------|--------------------|----------------|-------------------|-------------------|
| 133_03  | 0.4718  | 0.029  | 728,068     | 0                 | 210         | 210       | 8,809            | 8,809          | 3,354            | 3,354         | 3,466.99            | 3,466.99           | 0.9149         | 11                | 832               |
| 133_05  | 0.5605  | 0.0234 | 235,838     | 0                 | 48          | 48        | 16,020           | 16,020         | 5,062            | 5,062         | 4,913.29            | 4,913.29           | -1             | -1                | -1                |
| 133_01  | 0.4125  | 0.0202 | 1,481,910   | 0                 | 249         | 249       | 30,589           | 30,589         | 7,117            | 7,117         | 5,951.45            | 5,951.45           | 0.9543         | 11                | 1,601             |
| 133_04  | 0.4106  | 0.0187 | 1,741,472   | 0                 | 38          | 38        | 188,607          | 188,607        | 86,256           | 86,256        | 45,828.21           | 45,828.21          | 0.9602         | 11                | 1,578             |
| 133_11  | 0.5778  | 0.014  | 1,306,921   | 0                 | 311         | 311       | 16,999           | 16,999         | 4,117            | 4,117         | 4,202.32            | 4,202.32           | -1             | -1                | -1                |
| 133_12  | 0.6197  | 0.0227 | 2,799,616   | 0                 | 544         | 544       | 23,808           | 23,808         | 5,482            | 5,482         | 5,146.35            | 5,146.35           | -1             | -1                | -1                |
| 133_10  | 0.3437  | 0.017  | 3,169,218   | 0                 | 647         | 647       | 42,546           | 42,546         | 5,039            | 5,039         | 4,898.33            | 4,898.33           | -1                | -1          | -1                |
| 133_07  | 0.6259  | 0.0236 | 1,818,417   | 0                 | 233         | 233       | 32,650           | 32,650         | 9,875            | 9,875         | 7,805.71            | 7,805.71           | -1             | -1                | -1                |
| 133_06  | 0.6434  | 0.0244 | 2,762,762   | 0                 | 320         | 320       | 25,663           | 25,663         | 6,115            | 6,115         | 5,114.26            | 5,114.26           | -1             | -1                | -1                |
| 133_02  | 0.4026  | 0.0232 | 2,387,422   | 0                 | 257         | 257       | 27,117           | 27,117         | 7,998            | 7,998         | 7,723.84            | 7,723.84           | 0.9749         | 11                | 2,299             |


CheckM, identify the genes in a sequence, as it places a genome (in this case bins) on a tree and then by using phylogenetic analysis, classifies sets of genes that should be present in the genome. It takes into account the contamination and completeness of the sample. Those two values are estimated "by marker genes that are specific to a genome's inferred lineage within a reference genome tree"4. Contamination and completeness are percentages indicating genome/bin quality. Contamination in a sample can be a result of multiple sources, including the samples themselves during selection or laboratory contamination.
Based on the above table, we have an initial, informative map about our sample. Even though a number of bins are unrecognizable, we can see a basic taxonomic ID containing bacteria and archaea with many of them describing information such as phylum, class and order. We can use this output as a helper, when we try to reconstruct the phylogenetic tree of the samples.


# Functional annotation
Next step of our analysis is the annotation of the bins. Each bin contains, among others, genetic material which encodes into proteins. For annotation, we used Prokka, a tool that can recognize and label useful genomic information with the below command. The full script for Prokka [here]

`prokka --prefix $file $in_dir_129/$file.fa --outdir $out_dir_129/$file`

Prokka with the help of external prediction tools can identify the position of genetic material within contigs and then compare the result in well-known databases. Initially, it predicts Coding sequences (CDS), Ribosomal RNA genes (rRNA), Transfer RNA genes (tRNA), Signal leader peptides and Non-coding RNA and after the identification phase, associates the result with a large number of protein sequence databases. In the case w[here], no matches are found in any database, Prokka labels the specific sequence as "hypothetical protein".
![image](https://github.com/maridada/Genome-Analysis-2023/assets/128643923/bcd51ac5-e316-40ba-83eb-17b0166195e2)

 
# Basic phylogenetic placement of bins (Taxonomic ID).
We must construct a phylogeny in order to examine the relationships and evolutionary history of our organisms. We will be able to track the evolutionary development of our bins, their heritable characteristics, and those of other closely related creatures in this way. For this we used Phylophlan, a tool which is used for reconstructing phylogenetic trees and it is especially indicated for metagenomic analyses. ur script for Phylophlan here
We inserted our bins in the tree of life and Phylophlan produced the following trees: 
![image](https://github.com/maridada/Genome-Analysis-2023/assets/128643923/6d91ad0f-a8b7-4e06-bd36-8fdb0899d900)

![image](https://github.com/maridada/Genome-Analysis-2023/assets/128643923/887fc1f7-3777-4bfd-8193-6dc0aa86081a)

 
We can observe bins grouping together forming closely related neighbors, as well as bins creating their own clade. This is logical as our genomes reside in the same environment and they are closely related.
For more information and deeper understanding of the phylogenetic placement of each bin, take a look of the next block, Analyses of activity of different bins.


# Analyses of expression level of different bins
With the aid of BWA, a method for aligning low-divergent sequences against a reference genome, we first looked into the expression level in each RNA sample for each bin. Then, using HTSeq, we looked at the differential expression in each bin. This program reports the quantitative changes in expression levels between samples and is used to count reads that correspond to genomes..
The scripts for BWA and HTSeq [here] and [here]


