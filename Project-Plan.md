# Paper 3

## Analyses that we will perform:
________________________________________

### Preprocessing

Reads Quality Control – FastQC

1. Run on DNA trimmed reads.

2. Run on RNA untrimmed reads.

> Assess the quality of raw sequencing reads, including base quality, GC content, adapter contamination, and sequence duplication.

3. Reads Trimming – Trimmomatic

> Clean RNA reads by removing low-quality bases and sequencing adapters to ensure reliable downstream analysis.
Post-Trimming Quality Control – FastQC

4. Reassess RNA reads after trimming to confirm that quality issues have been resolved.

### DNA Assembly and Binning

1. DNA Assembly – MEGAHIT

> Assemble high-quality DNA reads into longer contigs using an optimized algorithm for complex metagenomic data.

2. Assembly Quality Control – CheckM / Quast

> Evaluate the assembly’s completeness, contamination, and structural metrics like N50 to ensure high-quality genome recovery.

3. Read Mapping for Binning

> Align cleaned DNA reads back to the assembled contigs to determine coverage depth, which helps distinguish different genomes in the community.

4. Genome Binning – Metabat2

> Group contigs into individual genome bins based on sequence composition and read coverage patterns.

5. Genome Bin Quality Assessment – CheckM

> Check each genome bin for completeness and contamination using lineage-specific marker genes.

### Phylogeny

1. Ribosomal Marker Identification – Phylosift

> Identify conserved ribosomal protein genes from bins for phylogenetic tree construction.
Phylogenetic Tree Building – RAxML or GTDB-Tk

> Construct a genome-based tree to determine evolutionary relationships and assign taxonomy to uncultivated microbial lineages.

### Genome Annotation

1. Structural and Functional Annotation – Prokka

> Predict genes, rRNAs, tRNAs, and assign preliminary function to each gene in a bin.
Functional Enrichment – eggNOG-mapper

> Map genes to functional databases (e.g., KEGG, COG) to infer pathways and potential metabolic roles.

### Activity Analysis (Metatranscriptomics)

1. RNA Read Mapping

> Map RNA reads back to the genome bins to identify which genes are being actively transcribed in each environmental condition.

2. Gene Expression Quantification – featureCounts / HTSeq

> Count how many RNA reads align to each gene to quantify transcriptional activity across different environmental samples.
________________________________________

## Time Frame and Checkpoints

> Defining Checkpoint: Completion of DNA assembly is a major milestone that enables binning, annotation, and RNA mapping.

Estimated Time per Step (based on the paper’s appendix):

•	Reads QC: 15 min

•	RNA trimming: ~30 min

•	DNA assembly: ~6 hours

•	Binning: ~30 min

•	Assembly evaluation: 45 min – 2 hours

•	Annotation: 1–2 hours per bin

•	RNA mapping and quantification: 1–3 hours per sample

•	Phylogenetic placement: several hours depending on size
________________________________________

## Type of Data

Sequencing Technologies

> DNA: Illumina HiSeq 2000, paired-end 100 bp reads, 180 bp insert size

> RNA: Illumina HiSeq 2000, paired-end 100 bp reads, after rRNA depletion

Data Type

> Metagenomics (DNA): Whole-genome shotgun sequencing of microbial communities

> Metatranscriptomics (RNA): Sequencing of community mRNA to assess gene expression in situ
________________________________________

Biological Source:

•	Environment: Northern Gulf of Mexico (nGOM) hypoxic coastal zone

•	Sample Type: Seawater (10 L), filtered through 2.7 µm prefilter and 0.22 µm Sterivex filter

•	Preservation: Filters stored in RNAlater at −20°C

•	Sampling Sites:

o	Six stations (D1, D2, D3, E2, E2A, E4) representing both hypoxic and oxic water layers

o	Samples collected from near-bottom waters (depths of 8–30 m)
