# Paper 3

## Analyses Overview

### Preprocessing

**Step 1 - FastQC on DNA Trimmed and RNA Untrimmed Reads**
- Run FastQC on DNA trimmed reads
- Run FastQC on RNA untrimmed reads
> Assess base quality, GC content, adapter contamination, and duplication.

**Step 2 - Trimmomatic on RNA Untrimmed**
> Remove adapters and low-quality bases from RNA reads.

**Step 3 - FastQC on RNA Trimmed**
> Confirm trimming effectiveness with post-trim QC.

________________________________________

### DNA Assembly and Binning

**Step 4 - First MEGAHIT DNA Assembly**
> Assemble DNA reads into contigs optimized for metagenomes.

**Step 4.1 - Second MEGAHIT Assembly (optional)**
> Improve assembly if needed (it was needed).

**Step 5 - QUAST for Assembly Quality**
> Assess N50, GC content, number of contigs, etc.

**Step 6 - MetaBAT2 Genome Binning**
- Step 6: First binning round
- Step 6.1: Second binning round
- Step 6.2: Third binning round
> Cluster contigs into MAGs based on sequence composition and coverage.

**Step 7 - CheckM for Bin Quality**
> Evaluate completeness and contamination using lineage-specific markers.

________________________________________

### Phylogenetic Placement

**Step 8 - GTDB-Tk Phylogenetic Assignment**
> Assign taxonomy and build a tree using reference genomes.

________________________________________

### Genome Annotation

**Step 9 - Prokka for Structural & Functional Annotation**
> Predict genes, rRNAs, tRNAs and annotate functions.

________________________________________

### Metatranscriptomics (Activity Analysis)

**Step 10 - RNA Read Mapping to MAGs using BWA**
> Map RNA reads to genome bins.

**Step 11 - Gene Expression Quantification with HTSeq**
> Count mapped reads per gene to quantify transcriptional activity.

________________________________________

## Data Overview

### Sequencing Platforms

- **DNA**: Illumina HiSeq 2000, paired-end 100 bp, 180 bp insert
- **RNA**: Illumina HiSeq 2000, paired-end 100 bp, rRNA-depleted

### Data Types

- **Metagenomics (DNA)**: Whole-genome shotgun sequencing
- **Metatranscriptomics (RNA)**: mRNA sequencing for in situ expression analysis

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
