# Project Title:
 Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico“dead zone”

## Objective:
The objective of this project is to replicate the investigation in the scientific paper titled “Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico(nGom)’dead zone’”. This study aims to identify bacteria in different regions of the dead zones in the Northern Gulf of Mexico and to determine their metabolic activities by re-analysing the data in a similar way like the authors of the above-mentioned paper.

## Basic analyses and software:
|S/No| Analysis | Software |
|--| -------- | -------- |
|1 | Reads preprocessing; trimming+ quality check (before and after) | FastQC, Trimmomatic, |
|2 | Metagenome assembly. | Megahit, Trinity, Quast | 
|3 | Binning | Metabat |
|4 | Quality check of assembly and bins | CheckM |
|5 | Basic phylogenetic placement of bins (Taxonomic ID) | Phylophlan/BWA |
|6 | Functional annotation | Braker |
|7 | Analysis of activity (expression level) of different bins | R-Programme |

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

![ga pp](https://user-images.githubusercontent.com/128643923/228319754-ae26417c-cd67-46fd-afa9-2e402ec0ada4.png)

## Input and Output Data:
**Input data:** a trimmed sub-set of sequencing reads of bacterioplankton samples collected in the dead zone of Northern Gulf of Mexico downloaded from the NCBI Sequence Read Archive (SRA).
**Output data:** Genomic binned contigs with taxonomic and functional annotations

## To note;
* **Impact of Subset of Data:** The use of a subset of data may influence the outcome of the results. However, it is still possible to make meaningful conclusions based on the analysis of a representative subset of the data.
* **Importance of Trimming Raw Sequencing Reads:** Trimming raw sequencing reads is important to remove low quality data that can lead to errors in downstream analysis. It also reduces the computational time required for subsequent analysis.
* **Metagenome Assembly vs Eukaryotic Genome Assembly:** Metagenome assembly and eukaryotic genome assembly are two different approaches to sequencing and analyzing genetic material. Metagenome assembly is different from eukaryotic genome assembly in that metagenome assembly involves the assembly of sequences from multiple organisms, while eukaryotic genome assembly involves the assembly of sequences from a single organism.  
Eukaryotic genome assembly involves sequencing the entire genome of a single organism and then assembling the sequence reads into a complete genome. This is typically done using high-coverage sequencing technologies, such as Illumina or PacBio, and involves multiple rounds of assembly and error correction. Metagenome assembly, on the other hand, involves sequencing and assembling genetic material from multiple organisms in a complex community, such as a microbial community. Metagenome assembly can be done using a variety of sequencing technologies, including Illumina, PacBio, and Oxford Nanopore. The resulting metagenome assembly consists of numerous contigs, which represent a mixture of sequences from different organisms in the community.
Metagenome assembly is a more challenging task because of the complexity of the mixture of sequences from multiple organisms. In addition, metagenome assembly often requires more advanced computational techniques, such as binning and taxonomic classification, to identify and separate sequences from different organisms in the community. Despite these challenges, metagenome assembly is a powerful tool for understanding the structure and function of microbial communities in various environments.
* **Binning:** Binning involves clustering contigs based on their coverage and composition to generate genomic bins representing different bacterial species.

