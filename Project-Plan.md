# Project Title:
 Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico“dead zone”

## Objective:
The objective of this project is to replicate the investigation in the scientific paper titled “Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico(nGom)’dead zone’”. This study aims to identify bacteria in different regions of the dead zones in the Northern Gulf of Mexico and to determine their metabolic activities by re-analysing the data in a similar way like the authors of the above-mentioned paper.

## Basic analyses and software:
|S/No| Analysis | Software | Time| Date|
|--| -------- | -------- |---| ----|
|1 | Reads quality check: before and after | FastQC | 15m| 31/03
|2 | Trimming of RNA reads | Trimmomatic| 6h | 13/04
|3 | Metagenome assembly | Megahit | 6h| 14/04 
|4 | Binning | Metabat | 30min| 18/04
|5 | Evaluation of assembly and bins | CheckM/Quast | 2h/45m | 19/04
|6 | Functional annotation | prokka | 1h | 25/04
|7 | Phylogenetic placement | Phylophlan | 6h | 25-26/04
|8 | Aligner | BWA | 4-6h| 02/05
|9 | Analysis of Expression | HTSeq |  | 02/05

Extra analyses:
* Abundance of different organisms/bins.
* Refine taxonomic ID of assembled genomes.
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chosen gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc).
* Comparisons across bins (pathways, expression of certain genes groups, etc).
* Comparative genomics of bins
* Ortholog gene clustering of bins

## Order of Analysis:
The order of the analysis would typically be:
1. Reads quality check: It involves assessing the quality of the raw sequencing reads generated from a metagenomic sample. The quality check step is important because it helps to identify any issues with the sequencing data that may impact downstream analysis.
2. Trimming of RNA data: 
3. Metagenome assembly: The high-quality reads are assembled into contiguous sequences called contigs, using megahit which may attempt to reconstruct the original DNA sequences from the overlapping reads.
4. Binning: The assembled contigs will be assigned to their respective organisms and it involves grouping the contigs based on sequence similarity, coverage, and other features.
5. Evaluation of assembly and bins: In this step, the quality of the assembly and bins is evaluated using various metrics such as completeness, contiguity, and accuracy. This helps to ensure that the assembly and binning process was successful.
6. Functional annotation: prediction of the functions of contigs. This involves comparing the contig sequences to existing databases of known genes and proteins.
7. Phylogenetic placement: This step involves placing the assembled contigs and predicted genes/proteins into a phylogenetic context. This is done by comparing their sequences to those of known organisms in a phylogenetic tree.
8. Aligner: This step involves aligning the assembled contigs to a reference genome, which can help to identify any differences or similarities between the metagenomic sample and known organisms.
9. Analysis of Expression

![ga pp](https://user-images.githubusercontent.com/128643923/228534536-de123bd0-d94b-47ee-845f-4fed1305c947.png)

## Input and Output Data:
**Input data:** a trimmed sub-set of sequencing reads of bacterioplankton samples collected in the dead zone of Northern Gulf of Mexico downloaded from the NCBI Sequence Read Archive (SRA).
**Output data:** Genomic binned contigs with taxonomic and functional annotations

## Data Management Plan
![data mngt plan](https://user-images.githubusercontent.com/128643923/228557270-591953e3-49eb-4a66-b1a3-1e27ed049b43.png)
