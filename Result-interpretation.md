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

What’s good:

1. No Ns: A clean assembly with no undetermined bases.

2. Some long contigs: A few contigs ≥ 100 kb and ≥ 50 kb suggest assembly succeeded in some regions.

3. GC content looks biologically reasonable.

What’s not ideal:

1. Low N50 (1.5 kb): Indicates the assembly is highly fragmented. Typically, you'd aim for 10–50 kb or more for a better-quality draft genome.

2. Very high number of contigs: 74k+ is on the high end, indicating short read lengths or a complex/metagenomic sample, or perhaps insufficient filtering.

3. L50 of 11,904: It takes nearly 12,000 contigs to cover half the genome. For a high-quality assembly, you'd want this number much lower.