# Project Title:
 Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico“dead zone”

## Objective:
The objective of this project is to replicate the investigation in the scientific paper titled “Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico(nGom)’dead zone’”. This study aims to identify bacteria in different regions of the dead zones in the Northern Gulf of Mexico and to determine their metabolic activities by re-analysing the data in a similar way like the authors of the above-mentioned paper.

## Basic analyses and software:
| Analysis | Software |
| -------- | -------- |
| Reads preprocessing; trimming+ quality check (before and after) | FastQC, Trimmomatic, |
| Metagenome assembly. | Megahit, Trinity, Quast | 
| Binning | Metabat |
| Quality check of assembly and bins | CheckM |
| Basic phylogenetic placement of bins (Taxonomic ID) | Phylophlan/BWA |
| Functional annotation | Braker |
| Analysis of activity (expression level) of different bins | R-Programme |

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
1. Reads preprocessing: Trimmomatic or FastQC will be used to remove adapter sequences, low quality bases, and reads below a certain length threshold. The output will be a set of high quality reads.
2. Metagenome assembly; Megahit, Trinity, or Quast will be used to assemble the high quality reads into contigs
3. Binning; Metabat will be used to cluster contigs into genomic bins
4. Quality check of assembly and bins to assess the completeness and contamination of the genomic bins and assign them to taxonomic units using CheckM.
5. Basic phylogenetic placement of bins (Taxonomic ID) using Phylophlan/BWA.
6. Functional annotation and identification of genes using Braker.
7. Analysis of activity (expression level) of different bins using R-programming.


![(C:\Users\tosyn\OneDrive\Desktop\Period 4\Genome Analysis\ga-pp)]
