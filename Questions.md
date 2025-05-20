Paper 3

# Gulf of Mexico "Dead Zone" Metagenomic Study — Summary and Practical Workflow

## 1. What are “dead zones” in the Gulf of Mexico, and what aspects did the authors focus on?

- **Dead zones** are marine areas with dissolved oxygen (DO) levels below 2 mg/L, making them inhospitable to most marine life.
- The **northern Gulf of Mexico (nGOM)** experiences seasonal hypoxia due to nutrient runoff (nitrogen, phosphorus) from rivers like the Mississippi, causing algal blooms.
- When algae die, microbial decomposition consumes oxygen, creating hypoxic zones.
- The study focused on:
  - The role of **uncultivated bacterioplankton lineages** (MGII, SAR406, SAR202, and others).
  - Understanding **biogeochemical cycling** and **metabolic activity** of microbes during hypoxia.
  - Using **metagenomics and metatranscriptomics** to link taxonomy to function.

---

## 2. What sequencing data were used and why?

- **Metagenomic DNA sequencing**: For reconstructing microbial genomes.
- **Metatranscriptomic RNA sequencing**: For assessing gene expression and metabolic activity.
- Using both allows:
  - Detection of what microbes are present (DNA),
  - Identification of which genes are **active** (RNA),
  - **Functionally linking community composition to ecological processes**.

---

## 3. Will using a subset of the data influence lab results?

- **Yes**, to some extent:
  - A subset may miss rare taxa or underestimate diversity.
  - Loss of low-abundance functions or expression profiles is possible.
  - However, focused questions on dominant species or major pathways can still be addressed effectively.
  - Proper subset selection is key to maintaining **representative conclusions**.

---

## 4. What is read trimming and why is it important?

- **Read trimming** involves:
  - Removing low-quality bases and adapter sequences,
  - Filtering out short or ambiguous reads.
- **Why it matters**:
  - Improves accuracy of **assembly**, **binning**, and **mapping**,
  - Reduces sequencing artifacts and computational noise.

---

## 5. What is the first major step? How is metagenome assembly different from eukaryotic genome assembly?

- **First major step**: Quality filtering and **assembly of reads** into contigs.
- Differences:
  - Metagenomic data is from **mixed species**.
  - Assemblers must handle **heterogeneous coverage**, **strain-level variation**, and **repetitive elements**.
  - Requires **binning** to separate contigs into individual genomes (MAGs).

---

## 6. What is binning and what are the steps involved?

- **Binning**: Grouping assembled contigs into MAGs (metagenome-assembled genomes).
- **Steps**:
  1. Fragment contigs for analysis.
  2. Cluster by:
     - Tetranucleotide frequency,
     - GC content,
     - Coverage across samples.
  3. Visualize with ESOM maps or use automatic binning tools (e.g., MetaBAT, MaxBin).
  4. **Quality control** using CheckM (for completeness & contamination).

---

## 7. How are genomes assigned to taxonomic units?

- **Methods**:
  - **Concatenated ribosomal protein trees** (low horizontal gene transfer).
  - **16S rRNA gene comparison** via BLAST.
  - Tools used:
    - **CheckM** (marker gene analysis),
    - **AAI (Average Amino Acid Identity)** for clade/subclade classification.
    - **Phylosift**, **RAxML**, and **FastTree2** for phylogenetic inference.

---

## 8. What metabolic functions were found, and how to analyze them?

- **Observed functions**:
  - **Aerobic respiration** (cytochrome c oxidase),
  - **Anaerobic pathways**:
    - DNRA (dissimilatory nitrate reduction),
    - Sulfur reduction,
    - Nitrous oxide reduction.
  - **Carbon metabolism**:
    - Complex carbohydrate degradation (cellulose, chitin, algal polysaccharides),
    - Active **CAZy (Carbohydrate-Active enzyme)** gene expression.

- **Practical steps to analyze**:
  1. Annotate bins (e.g., with **Prokka** or **DRAM**).
  2. Search for key metabolic genes (e.g., nitrate reductase, sulfur reductase).
  3. Map metatranscriptomic reads to genes (e.g., with **BWA**, **featureCounts**).
  4. Visualize expression (e.g., **RPKM** heatmaps).
  5. Use pathway databases (e.g., **KEGG**, **MetaCyc**) for interpretation.

---

## 9. Suggested Working Directory Structure

```bash
GA_Project/
├── data/
│   ├── raw_reads/
│   │   ├── sample1_R1.fastq.gz
│   │   └── sample1_R2.fastq.gz
│   └── metadata/
├── qc/
│   ├── trimmed_reads/
│   └── fastqc_reports/
├── assembly/
│   └── contigs.fasta
├── binning/
│   ├── bins/
│   └── binning_stats/
├── annotation/
│   └── prokka_output/
├── taxonomy/
│   └── checkm/
├── expression/
│   ├── mapped_reads/
│   └── gene_expression_tables/
├── results/
│   └── metabolic_profiles/
└── scripts/
    └── analysis_pipeline.nf
