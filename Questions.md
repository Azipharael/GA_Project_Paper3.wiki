# 1. What are “dead zones” in the Gulf of Mexico, and what aspects did the authors focus on?

- **Dead zones** are hypoxic areas (DO < 2 mg/L) in marine environments.
- In the **northern Gulf of Mexico (nGOM)**, nutrient runoff (especially nitrogen) causes algal blooms → decomposition → oxygen depletion.
- The study focused on:
  - Microbial roles during hypoxia using **genome-resolved metagenomics**.
  - Metabolic potential and activity of **uncultivated lineages** (e.g., MGII, SAR406, SAR202).
  - **Carbon, nitrogen, and sulfur cycling** during low oxygen events.

---

# 2. What sequencing data were used for genome assembly? Why more than one type?

- **Types of data used**:
  - Metagenomic **DNA** (assembled into MAGs).
  - Metatranscriptomic **RNA** (for gene expression).
- **Why both?**
  - **DNA** reveals potential functions (genes).
  - **RNA** reveals active functions (expressed genes).
  - Combines structure with function.

---

# 3. Will using a subset of the data affect our lab results?

- **Yes**, potential impacts include:
  - Missing rare or low-abundance taxa.
  - Reduced resolution in expression analysis.
- **However**, your pipeline includes both DNA and RNA workflows. If the subset is well-chosen, you’ll still obtain meaningful taxonomic and functional insights, especially for dominant groups.

---

# 4. What is read trimming and why is it useful?

- **Performed using**: `Trimmomatic` (Step 2).
- **Purpose**:
  - Removes adapters and low-quality bases.
  - Improves **assembly**, **mapping**, and **expression quantification**.
  - Ensures only high-quality reads are passed downstream.

---

# 5. What is the first major step? How is metagenome assembly different from eukaryotic genome assembly?

- First major step: **Quality control** (FastQC) → **Assembly** (MEGAHIT).
- Differences:
  - Metagenomes are mixed-community samples.
  - Requires **de novo assembly** with uneven coverage.
  - Tools like **MEGAHIT** can handle mixed-species input efficiently.

---

# 6. What is binning and what steps are involved?

- **Binning** = grouping contigs into draft genomes (MAGs).
- You used **MetaBAT2** (Steps 6–6.2).
- Steps:
  1. Cluster contigs by tetranucleotide frequency and coverage.
  2. Perform multiple rounds to refine bins.
  3. Assess with **CheckM** for completeness and contamination.

---

# 7. How are genomes assigned to taxonomic units?

- You used **GTDB-Tk** (Step 8).
- Steps:
  - Uses **marker genes** and a reference tree to place genomes.
  - Provides taxonomic ranks from domain to genus/species.
  - More accurate than 16S-only approaches.

---

# 8. What are the metabolic functions discovered in the study? How would you analyze them?

- **Discovered functions**:
  - Aerobic & anaerobic respiration (e.g., nitrate, nitrite, sulfur reduction).
  - Complex carbohydrate degradation (e.g., chitin, algal polysaccharides).
  - CAZy enzyme activity and expression.

- **Your analysis workflow**:
  1. Annotate MAGs with **Prokka** (Step 9).
  2. Map RNA reads to MAGs using **BWA** (Step 10).
  3. Quantify gene expression with **HTSeq** (Step 11).
  4. Identify active pathways via gene hits and RPKM data.

---

## 🗂️ Pipeline Steps

```text
Step 1   - FastQC on trimmed DNA and untrimmed RNA
Step 2   - Trimmomatic on RNA reads
Step 3   - FastQC on trimmed RNA
Step 4   - First Megahit DNA Assembly
Step 4.1 - Second Megahit Assembly (optimized)
Step 5   - QUAST quality check of DNA assembly
Step 6   - First MetaBAT Binning
Step 6.1 - Second MetaBAT Binning
Step 6.2 - Third MetaBAT Binning
Step 7   - CheckM QC on Metabat bins
Step 8   - GTDB-Tk taxonomic assignment of MAGs
Step 9   - MAG annotation using Prokka
Step 10  - RNA mapping to MAGs using BWA
Step 11  - Gene expression quantification using HTSeq
