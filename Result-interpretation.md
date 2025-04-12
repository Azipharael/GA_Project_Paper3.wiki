# QC of DNA and RNA

**DNA trimmed QC**
> SRR4342133_1.paired.trimmed.fastq.gz / SRR4342133_2.paired.trimmed.fastq.gz

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone).

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 38 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) have roughly equal representation. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Because the GC content is skewed, there could be contamination or unexpected sequence composition.

> SRR4342129_1.paired.trimmed.fastq.gz / SRR4342129_2.paired.trimmed.fastq.gz

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone).

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) have roughly equal representation. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. While better than the other sequence, because the GC content is skewed, there could be contamination or unexpected sequence composition.

**RNA untrimmed QC**
> SRR4342137.1_fastqc / SRR4342137.2_fastqc

Per Base Sequence Quality:
- The quality scores are not good because they drop significantly in the 3'end.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate heavily. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is almost perfect but there is still an overrepresentation of the GC content which means there could be contamination or unexpected sequence composition.

> SRR4342139.1_fastqc / SRR4342139.2_fastqc

Per Base Sequence Quality:
- The quality scores are not good because they drop significantly in the 3'end.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate heavily. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is almost perfect but there is still an overrepresentation of the GC content which means there could be contamination or unexpected sequence composition.

**RNA trimmed QC**
> SRR4342137.1_fastqc / SRR4342137.2_fastqc

The second sequence of the pair is worse than the first, specifically in base quality and GC content.

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone). Indicating that trimming provides better results.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate slightly, an improvement with the trimming. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is good enough.

> SRR4342139.1_fastqc / SRR4342139.2_fastqc

Per Base Sequence Quality:
- The quality scores across all bases appear good because they are mostly above Q30 (green zone). Indicating that trimming provides better results.

Per Sequence Quality Scores:
- Most sequences have a high mean quality score of 37 (above Q30), so the dataset is of good quality.

Per Base Sequence Content:
- All four nucleotide bases (A, T, G, C) flucuate slightly, an improvement with the trimming. (Any bias (e.g., overrepresentation of G or C) may indicate adapter contamination or amplification biases)

Per Sequence GC Content:
- A normal GC distribution follows the expected pattern for the species or sample type. Here it is good enough.

# QC of DNA Assembly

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

# QC of DNA Binning

## 1st Try

### Summary of Bin Quality:

1. High-Quality Bins:

- **`bin_.8`**: 100% completeness, 0% contamination, low strain heterogeneity → **high-quality bin**

- **`bin_.7`**: 98.59% completeness, 1.32% contamination → **good bin**

2. Low-Quality Bins:

- **`bin_.12`**: 0% completeness, 0% contamination → **problematic bin** (possibly empty or incorrect)

- **`bin_.16`**: 88.06% completeness, 22.13% contamination, 50% strain heterogeneity → **poor bin** (high contamination or mixed strains)

3. Bins with High Contamination:

- **`bin_.3`**: 86.41% completeness, 94.32% contamination → **low-quality bin** (high contamination)

- **`bin_.13`**: 58.38% completeness, 7.93% contamination, 60% strain heterogeneity → **low-quality bin** (high heterogeneity and contamination)

---

### Conclusion:

1. High-Quality Bins**: 

  - `bin_.8` and `bin_.7` are reliable bins with good completeness and low contamination.
  
2. Problematic Bins**: 

  - `bin_.12` and `bin_.3` have significant issues, including zero completeness or high contamination. These bins should be reviewed for possible re-binning or filtering.

3. Bins with High Contamination and Heterogeneity**: 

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

1. **High-Quality Bins:**

- **`bin_.2`**: 97.63% completeness, 0% contamination, 0% strain heterogeneity → **high-quality bin**
  
- **`bin_.10`**: 95.41% completeness, 1.77% contamination, 0% strain heterogeneity → **high-quality bin**
  
- **`bin_.4`**: 91.35% completeness, 1.71% contamination, 0% strain heterogeneity → **high-quality bin**

2. **Low-Quality Bins:**

- **`bin_.29`**: 91.67% completeness, 120.40% contamination, 49.17% strain heterogeneity → **problematic bin** (high contamination and strain heterogeneity)
  
- **`bin_.24`**: 78.39% completeness, 37.23% contamination, 22.79% strain heterogeneity → **low-quality bin** (high contamination and strain heterogeneity)

- **`bin_.25`**: 50.39% completeness, 6.77% contamination, 63.41% strain heterogeneity → **poor bin** (high contamination and high heterogeneity)

3. **Bins with High Contamination:**

- **`bin_.3`**: 74.14% completeness, 28.43% contamination, 83.64% strain heterogeneity → **low-quality bin** (high contamination and strain heterogeneity)

- **`bin_.19`**: 73.68% completeness, 27.91% contamination, 97.14% strain heterogeneity → **low-quality bin** (high contamination and strain heterogeneity)

- **`bin_.7`**: 40.67% completeness, 0% contamination, 0% strain heterogeneity → **problematic bin** (likely incomplete bin with low completeness)

---

### Conclusion:

1. **High-Quality Bins**:
  
  - **`bin_.2`, `bin_.10`, and `bin_.4`** are reliable bins with high completeness and low contamination, making them suitable for downstream analysis.

2. **Problematic Bins**:

  - **`bin_.29`, `bin_.24`, and `bin_.25`** show significant contamination and strain heterogeneity. These bins may need further review or exclusion to avoid inaccurate analysis.

3. **Bins with High Contamination and Heterogeneity**:

  - **`bin_.3`, `bin_.19`, and `bin_.7`** show high contamination or strain heterogeneity, suggesting they are unreliable. These bins should be handled with caution and might need re-binning or removal from the dataset.

### High quality bins species:

1. bin_.2: 97.63% completeness, 0% contamination, 0% strain heterogeneity.

> Species: k__Bacteria (UID2565)

2. bin_.10: 95.41% completeness, 1.77% contamination, 0% strain heterogeneity.

> Species: c__Gammaproteobacteria (UID4274)

3. bin_.4: 91.35% completeness, 1.71% contamination, 0% strain heterogeneity.

> Species: k__Bacteria (UID3187)

### Conclusion:

* Assembly 1 (shorter k-mers, shorter min contig length) tends to produce higher-quality bins with higher completeness and low contamination, though it seems focused on a narrower group of species (k__Bacteria (UID203)).

> k-list 79,89,99

* Assembly 2 (longer k-mers, longer min contig length) produces high-quality bins as well but with slightly higher contamination and more diverse species, which may lead to more variation in bin quality. The diversity of species in the second assembly may explain why the bins have more contamination compared to the first assembly.

> k-list 59,69,89,109

> min-contig-len 1000