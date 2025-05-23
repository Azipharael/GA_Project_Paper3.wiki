# QC of DNA and RNA

Quality control (QC) ensures the integrity and usability of sequencing data before downstream analysis. High base quality (Q > 30) across reads suggests a low error probability, crucial for reliable assembly and annotation.

RNA QC evaluates the readiness of transcriptomic data for downstream analyses like differential expression and assembly. Unlike DNA, RNA reads are often more variable, particularly at the 3' end due to fragmentation and library preparation biases.

## **DNA trimmed QC**

![SRR4342133_1 paired trimmed_fastqc](https://github.com/user-attachments/assets/4022fc70-9eaa-42d5-b7dd-c0b12ca6a8f2)

> SRR4342133_1.paired.trimmed.fastq.gz 

![SRR4342133_2 paired trimmed_fastqc](https://github.com/user-attachments/assets/5ab9c071-1f8b-405a-9965-0db6e6cf1573)

> SRR4342133_2.paired.trimmed.fastq.gz

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone).

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 38 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) have roughly equal representation. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Because the GC content is skewed, there could be contamination or unexpected sequence composition.

---------------------

![SRR4342129_1 paired trimmed_fastqc](https://github.com/user-attachments/assets/705a1a73-8c99-4860-9cb2-0101730ed894)

> SRR4342129_1.paired.trimmed.fastq.gz

![SRR4342129_2 paired trimmed_fastqc](https://github.com/user-attachments/assets/e82dd705-97b3-4afa-b5a7-2da0f560078b)

> SRR4342129_2.paired.trimmed.fastq.gz

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone).

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) have roughly equal representation. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. While better than the other sequence, because the GC content is skewed, there could be contamination or unexpected sequence composition.

Overall, the DNA sequences are of high quality, suitable for reliable genome assembly. The even base content and strong GC distribution reflect accurate sequencing, although slight GC skewing should be monitored for contamination.

## **RNA untrimmed QC**

![SRR4342137 1_fastqc](https://github.com/user-attachments/assets/9cfa9975-f81b-4e1b-8dea-8143c243e3ed)

> SRR4342137.1_fastqc

![SRR4342137 2_fastqc](https://github.com/user-attachments/assets/ecf337f5-774d-47b4-acda-0e9a9f03d1f1)

> SRR4342137.2_fastqc

Per Base Sequence Quality:
- The quality scores are not good because they drop significantly in the 3'end.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate heavily. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is almost perfect but there is still an overrepresentation of the GC content which means there could be contamination or unexpected sequence composition.

---------------------

> SRR4342139.1_fastqc / SRR4342139.2_fastqc

![SRR4342139 1_fastqc](https://github.com/user-attachments/assets/28498446-1246-4d31-8547-ab631ef38f7a)

> SRR4342139.1_fastqc

![SRR4342139 2_fastqc](https://github.com/user-attachments/assets/da77fac5-214e-456c-86ce-82c00e0a913c)

> SRR4342139.2_fastqc

Per Base Sequence Quality:
- The quality scores are not good because they drop significantly in the 3'end.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate heavily. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is almost perfect but there is still an overrepresentation of the GC content which means there could be contamination or unexpected sequence composition.

While RNA data shows 3' end degradation, trimming and filtering steps are expected to resolve this. The base content fluctuations and slight GC overrepresentation should be monitored during the trimming process.

## **RNA trimmed QC**

![SRR4342137_1_trimmed_fastqc](https://github.com/user-attachments/assets/b61a5e67-23fd-478a-96e9-ba41b2902a1f)

> SRR4342137.1_fastqc

![SRR4342137_2_trimmed_fastqc](https://github.com/user-attachments/assets/74622bb8-1ef7-4344-9ec7-25dd95eb5263)

> SRR4342137.2_fastqc

The second sequence of the pair is worse than the first, specifically in base quality and GC content.

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone). Indicating that trimming provides better results.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate slightly, an improvement with the trimming. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is good enough.

---------------------

![SRR4342139_1_trimmed_fastqc](https://github.com/user-attachments/assets/7888ca17-5444-4832-b777-796163bd963a)

> SRR4342139.1_fastqc 

![SRR4342139_2_trimmed_fastqc](https://github.com/user-attachments/assets/5faa299e-8d19-4703-81d2-aabbb426848d)

> SRR4342139.2_fastqc

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone). Indicating that trimming provides better results.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate slightly, an improvement with the trimming. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is good enough.

Post-trimming improvements suggest the data is now suitable for transcriptome assembly or alignment-based analyses, with reduced biases and contamination risks.

# QC of DNA Assembly

Genome assembly metrics like N50, L50, and contig length are critical indicators of assembly completeness and fragmentation. High N50 and low L50 values signify better contiguity and less fragmentation.

## 1st Try

Parameters:

* k-list 79,89,99
* kmin-1pass

What’s good:

1. No Ns: A clean assembly with no undetermined bases.

2. Some long contigs: A few contigs ≥ 100 kb and ≥ 50 kb suggest assembly succeeded in some regions.

3. GC content looks biologically reasonable.

What’s not ideal:

1. Low N50 (1.5 kb): Indicates the assembly is highly fragmented. Typically, you'd aim for 10–50 kb or more for a better-quality draft genome.

2. Very high number of contigs: 74k+ is on the high end, indicating short read lengths or a complex/metagenomic sample, or perhaps insufficient filtering.

3. L50 of 11,904: It takes nearly 12,000 contigs to cover half the genome. For a high-quality assembly, you'd want this number much lower.

## 2nd Try

Parameters:

* k-list 59,69,89,109
* min-contig-len 1000
* kmin-1pass

Comparison to the previous try out:

### 📈 Comparative Summary (Now with Parameters in Mind):

| Metric                    | Previous (`k=79,89,99`) | New (`k=59,69,89,109`) | Comment                          |
|--------------------------|--------------------------|--------------------------|----------------------------------|
| Largest contig           | 147,726 bp               | **227,776 bp**           | ✅ Stronger with larger k        |
| N50                      | 1,505 bp                 | **2,526 bp**             | ✅ More contig continuity        |
| Total length             | 93.8 Mbp                 | **158.0 Mbp**            | ✅ More sequence captured        |
| # Contigs (≥1kb)         | 22,216                   | **68,154**               | ✅ Due to `--min-contig-len`     |
| GC content               | 48.08%                   | 48.44%                   | ~ Consistent                     |
| # N’s per 100 kbp        | 0.00                     | 0.00                     | ✅ No ambiguous bases            |

# DNA Binning using MetaBat

### **Comparison of MetaBAT2 Scripts**

| Feature                  | Script 1 (Basic Binning)                     | Script 2 (Filtered Binning)                | Script 3 (Full Pipeline)                   |
|--------------------------|---------------------------------------------|-------------------------------------------|-------------------------------------------|
| **Purpose**              | Binning without depth info                  | Binning with contig length filtering      | Full pipeline (mapping + depth-aware)     |
| **Input**                | Raw assembly (`final.contigs.fa`)           | Filtered contigs (≥2500 bp)               | Filtered contigs + mapped reads           |
| **Output Directory**     | `metabat_bins_2/`                           | `metabat_bins_3/`                         | `metabat_bins_with_mapping/`              |
| **Runtime (SBATCH -t)**  | 30 minutes                                  | 30 minutes                                | 2 hours                                   |
| **Key Modules**          | `MetaBat/2.12.1`                            | `MetaBat/2.12.1`                          | `bwa`, `samtools`, `MetaBat/2.12.1`       |
| **Contig Filtering**     | ❌ No                                       | ✅ `awk` (≥2500 bp)                       | ✅ `awk` (≥2500 bp)                       |
| **Depth File**           | ❌ No                                       | ❌ No                                     | ✅ `jgi_summarize_bam_contig_depths`      |
| **Read Mapping**         | ❌ No                                       | ❌ No                                     | ✅ BWA + samtools                         |
| **MetaBAT2 Parameters**  | Default                                     | `--minContig 2500`                        | `--minContig 2500`, `--minCV 0.5`, etc.   |
| **Use Case**             | Quick test                                  | Improved bins (no coverage)               | High-quality bins (coverage-aware)        |

# QC of DNA Binning

## 1st Try

### Summary of Bin Quality:

1. High-Quality Bins**: 

  - `bin_.8` and `bin_.7` are reliable bins with good completeness and low contamination.

2. Bins with High Contamination and Heterogeneity**: 

  - `bin_.16` and `bin_.13` should be treated with caution due to their high contamination or mixed strains, affecting the bin’s quality and accuracy.

### High quality bins species:

1. bin_.8: 100% completeness, 0% contamination, low strain heterogeneity.

> Species: k__Bacteria (UID203)

2. bin_.7: 98.59% completeness, 1.32% contamination.

> Species: k__Bacteria (UID203)

3. bin_.6: 100% completeness, 0% contamination, low strain heterogeneity.

> Species: k__Bacteria (UID203)

## 2nd Try

### Summary of Bin Quality:

1. **High-Quality Bins**:
  
  - **`bin_.2`, `bin_.10`, and `bin_.4`** are reliable bins with high completeness and low contamination, making them suitable for downstream analysis.

2. **Bins with High Contamination and Heterogeneity**:

  - **`bin_.3`, `bin_.19`, and `bin_.7`** show high contamination or strain heterogeneity, suggesting they are unreliable. These bins should be handled with caution and might need re-binning or removal from the dataset.

### High quality bins species:

1. bin_.2: 97.63% completeness, 0% contamination, 0% strain heterogeneity.

> Species: k__Bacteria (UID2565)

2. bin_.10: 95.41% completeness, 1.77% contamination, 0% strain heterogeneity.

> Species: c__Gammaproteobacteria (UID4274)

3. bin_.4: 91.35% completeness, 1.71% contamination, 0% strain heterogeneity.

> Species: k__Bacteria (UID3187)

## 3rd Try

1. **High-Quality Bins**:
  
  - **`bin_.1436`, `bin_.1462`, `bin_.1603`, `bin_.1825`, `bin_.1957`, `bin_.1969`, `bin_.2320`, and `bin_.3110`** are reliable bins with high completeness and low contamination, making them suitable for downstream analysis.

2. **Bins with High Contamination and Heterogeneity**:

  - **`bin_.1941`, `bin_.2575`, and `bin_.1184`** show high contamination or strain heterogeneity, suggesting they are unreliable. These bins should be handled with caution and might need re-binning or removal from the dataset.

### High quality bins species:

1. bin_.1436: 97.63% completeness, 0% contamination, 0% strain heterogeneity.

> Species: k__Bacteria (UID2565) - Taxonomic ID: Planctomycetaceae

https://www.sciencedirect.com/science/article/pii/S2950117224000189

2. bin_.1462: 86.32% completeness, 1.50% contamination, 33.33% strain heterogeneity.

> Species: k__Bacteria (UID1453) - Taxonomic ID: Actinobacteria

https://www.sciencedirect.com/science/article/pii/S2950117224000189

3. bin_.1603: 98.72% completeness, 3.07% contamination, 20.00% strain heterogeneity.

> Species: k__Bacteria (UID1453) - Taxonomic ID: Actinobacteria

https://www.sciencedirect.com/science/article/pii/S2950117224000189

4. bin_.1825: 98.48% completeness, 1.15% contamination, 0.00% strain heterogeneity.

> Species: c__Gammaproteobacteria (UID4274)

5. bin_.1957: 80.72% completeness, 0.00% contamination, 0.00% strain heterogeneity.

> Species: k__Bacteria (UID3187) - Putative Taxonomy: Calditerrivibrio sp. (1) / Nitrospira sp (1) /
Pseudomonadota bacterium (2)

(1) https://www.biorxiv.org/content/10.1101/2022.03.21.485241v1.full.pdf
(2) https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_014382245.1/

6. bin_.1969: 81.07% completeness, 3.42% contamination, 0.00% strain heterogeneity.

> Species: k__Bacteria (UID3187) - Putative Taxonomy: Calditerrivibrio sp. (1) / Nitrospira sp (1) /
Pseudomonadota bacterium (2)

(1) https://www.biorxiv.org/content/10.1101/2022.03.21.485241v1.full.pdf
(2) https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_014382245.1/

7. bin_.2320: 90.50% completeness, 2.56% contamination, 0.00% strain heterogeneity.

> Species: k__Bacteria (UID3187) - Putative Taxonomy: Calditerrivibrio sp. (1) / Nitrospira sp (1) /
Pseudomonadota bacterium (2)

(1) https://www.biorxiv.org/content/10.1101/2022.03.21.485241v1.full.pdf
(2) https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_014382245.1/

8. bin_.3110: 80.22% completeness, 0.00% contamination, 0.00% strain heterogeneity.

> Species: k__Bacteria (UID2495) - Taxonomic ID: Fidelibacterota bacterium

https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_014381725.1/

### Conclusion:

* Assembly 1 (shorter k-mers, shorter min contig length) tends to produce higher-quality bins with higher completeness and low contamination, though it seems focused on a narrower group of species (k__Bacteria (UID203)).

> k-list 79,89,99

* Assembly 2 (longer k-mers, longer min contig length) produces high-quality bins as well but with slightly higher contamination and more diverse species, which may lead to more variation in bin quality. The diversity of species in the second assembly may explain why the bins have more contamination compared to the first assembly.

> k-list 59,69,89,109

> min-contig-len 1000

* But in comparison with the previous try, Assembly 2 (filtered contigs ≥ 2500 bp, MetaBAT with stringent parameters) yields higher-quality bins with strong completeness and low contamination when mapping reads to the assembly and using a BAM file for depth estimation thereby improving bin accuracy by providing coverage-based resolution of contigs, enhancing the separation of genomes in complex communities.

> minContig 2500

> minCV 0.5

> minCls 200

> maxP 92

> minS 60

> t 4

# Annotation of metagenomes (bins) using Prokka

Prokka facilitates rapid annotation of bacterial genomes, identifying coding sequences (CDS), tRNAs, rRNAs, and functional gene annotations. This is crucial for understanding the metabolic capacity and ecological roles of the reconstructed genomes.

The annotation results underscore the ecological diversity and potential metabolic specialization of the recovered bins. ARGs and mobile elements hint at adaptability and gene flow within microbial communities, which could be explored further with metatranscriptomics or co-occurrence analysis.

# GTDB-Tk phylogenetic placement

GTDB-Tk enables the taxonomic classification of metagenome-assembled genomes (MAGs) using up-to-date phylogenetic trees and reference genomes, supporting evolutionary and ecological insights.

| **Bin**       | **Domain** | **Phylum**          | **Class**               | **Order**             | **Family**          | **Genus**         | **Species**            |
|---------------|------------|----------------------|-------------------------|-----------------------|---------------------|-------------------|------------------------|
| bin_.1436     | Bacteria   | Planctomycetota     | Planctomycetia          | Pirellulales          | UBA1268             | QWPN01            | N/A                    |
| bin_.1462     | Bacteria   | Actinomycetota      | Acidimicrobiia          | Acidimicrobiales      | UBA8592             | UBA8592           | N/A                    |
| bin_.1603     | Bacteria   | Actinomycetota      | Acidimicrobiia          | Acidimicrobiales      | Ilumatobacteraceae  | Ilumatobacter     | N/A                    |
| bin_.1825     | Bacteria   | Pseudomonadota      | Gammaproteobacteria     | Chromatiales          | Sedimenticolaceae   | VMDJ01            | N/A                    |
| bin_.1957     | Bacteria   | Marinisomatota      | UBA8477                 | UBA8477               | JABMPR01            | JABMPR01          | N/A                    |
| bin_.1969     | Bacteria   | Nitrospinota        | Nitrospinia             | Nitrospinales         | VA-1                | LS-NOB            | LS-NOB sp009873635     |
| bin_.2320     | Bacteria   | Nitrospinota        | Nitrospinia             | Nitrospinales         | VA-1                | Nitrohelix        | N/A                    |
| bin_.3110     | Bacteria   | Marinisomatota      | Marinisomatia           | Marinisomatales       | TCS55               | UBA2126           | N/A                    |

The GTDB-Tk analysis reveals evolutionary relationships and potential ecological niches of the assembled genomes. The identification of novel lineages is significant, warranting further investigation into their functional roles in the environment.

# Gene expression levels for different bins (metagenomes)

To assess the transcriptional activity of different bins (MAGs) based on coverage.

![iamge](https://github.com/user-attachments/assets/61188622-8419-4026-90de-abc58ecd4de4)

# Result Interpretation

## DNA Assembly and Binning:

The assemblies have varying contig sizes, N50, and numbers of contigs. The third assembly attempt yielded bins like bin_.1436, bin_.1462, bin_.1603, and others with high completeness and low contamination.

In the paper, they used metagenomic binning to reconstruct high-quality, nearly complete genomes from uncultivated lineages such as Marine Group II Euryarchaeota, SAR406, and SAR202, which are crucial for understanding their metabolic roles in low DO environments.

In the analysis, the bins are phylogenetically classified using GTDB-Tk, and I have species that relate to Planctomycetota, Actinomycetota, Pseudomonadota (e.g., Gammaproteobacteria), Marinisomatota, and Nitrospinota. Some of these groups, like Gammaproteobacteria and Nitrospinota, are known for their roles in nitrogen and sulfur cycling, similar to SAR406 and SAR202.

## Nitrogen and Sulfur Cycling:

In the paper, SAR406 and SAR202 are linked with nitrate reduction, dissimilatory nitrite reduction, and sulfur metabolism in hypoxic conditions.

My bins, particularly bin_.1825 (Gammaproteobacteria) and bin_.1969/bin_.2320 (Nitrospinota), may have similar metabolic potentials, given their taxonomic alignment with families known for sulfur and nitrogen cycling in marine environments.

## Metabolic Reconstruction

The paper discusses aerobic and anaerobic pathways, emphasizing **cytochrome oxidases**, **nitrate reductases**, and **sulfur reduction** mechanisms.

From my **Prokka annotations** and **HTSeq expression data**, I detected key coding sequences (CDSs) such as:

- **60kDa chaperonin (GroEL)** – stress adaptation and protein folding  
- **CTP synthase** – nucleotide biosynthesis  
- **D-alanyl-D-alanine carboxypeptidase (DacC)** – peptidoglycan remodeling  
- **Elongation factor G1 (EF-G)** – translation machinery  
- **Ferredoxin-dependent glutamate synthase** – nitrogen assimilation  
- **Polyamine aminopropyltransferase** – polyamine biosynthesis  
- **RuBisCO large chain** – CO₂ fixation (Calvin cycle)  
- **Sensor histidine kinase RosC** – environmental signal response  
- **Hypothetical proteins** – uncharacterized functions  

These genes support the metabolic versatility and functional capacity of the microbial community in redox-variable marine environments.

### 1. **Metabolic Overlaps**
- **Nitrogen and Sulfur Cycling**  
  - The presence of *Pseudomonadota* and *Nitrospinota*—coupled with genes like **ferredoxin-dependent glutamate synthase** and **sensor kinases**—indicates potential for **dissimilatory nitrate reduction to ammonium (DNRA)** and **sulfur signal sensing**, similar to SAR406 pathways described in Thrash et al.

- **Carbon Processing**  
  - The detection of **RuBisCO** suggests **carbon fixation capability**, possibly by Nitrospinota or other chemolithoautotrophs.
  - **DacC** and **polyamine biosynthesis genes** support active biomass production, consistent with roles in **organic matter degradation** and **community maintenance**.

### 2. **Oxygen Adaptations**
- Co-expression of genes involved in **aerobic metabolism** (e.g., **chaperonins**, **translation factors**) and potential **redox response regulation** (e.g., **RosC histidine kinase**) supports the hypothesis of **facultative anaerobic lifestyles**.
- These features mirror findings in the paper regarding **SAR406** and other lineages with dual respiratory capacity across **oxygen gradients**.

---

## Hypoxia Adaptation

In the reference study, **adaptation to low oxygen** is a critical ecological trait. Taxa like **SAR406** exhibited both **aerobic and anaerobic metabolic genes**, highlighting flexibility under hypoxic stress.

In our dataset:

- Expression of **ferredoxin-dependent glutamate synthase** points to **ammonia/nitrite utilization** under **low-oxygen conditions**.
- Presence of **chaperonins** and **EF-G** suggest **cellular stress responses** and **ongoing protein synthesis**, despite environmental constraints.
- **Sensor histidine kinase RosC** implies **environmental sensing**—potentially enabling transcriptional shifts in response to changing oxygen levels.
- **RuBisCO** suggests **alternative carbon fixation strategies**, common in **microaerophilic or anaerobic chemolithotrophs**.

Together, these results align with the paper’s findings and reinforce the ecological role of **redox-adapted microbial lineages** in hypoxic marine systems.

---

## Hypothetical Proteins

- **High Expression of Hypothetical Proteins**  
Indicates that a large fraction of the microbial community’s transcriptional activity is devoted to genes with unknown functions. These genes may represent:
  - Novel or lineage-specific proteins important for adaptation.
  - Regulatory or metabolic roles specific to the hypoxic coastal environment.
  - Proteins lacking conserved domains or homologs in current databases.

- **Environmental Adaptation**  
In hypoxic marine zones, microbes may rely on specialized and poorly characterized proteins to manage stress, redox changes, nutrient limitations, and community interactions.

- **Common Trend in Environmental Metagenomics**  
Environmental datasets often show a high percentage (30–60%) of expressed genes annotated as hypothetical, especially in uncultivated or poorly characterized taxa.

---

### Technical Considerations

- **Annotation Limitations**  
  Prokka labels genes as hypothetical when no strong homology or conserved domain is detected.
  
- **Read Counting Is Function-Agnostic**  
  HTSeq quantifies transcripts regardless of annotation, so high coverage reflects true transcriptional activity, not annotation confidence.

---

### Conclusion

The second assembly produced high-quality MAGs from key microbial lineages like Pseudomonadota and Nitrospinota, known for roles in nitrogen and sulfur cycling. Gene content and expression patterns—such as ferredoxin-dependent glutamate synthase, RuBisCO, and redox-sensing kinases indicate metabolic versatility and adaptation to low-oxygen conditions.

These findings align with the study (e.g., SAR406, SAR202) and support the presence of redox-adapted, functionally diverse microbes in hypoxic marine environments. High expression of hypothetical proteins suggests novel functions important for survival under environmental stress.