Steps done:

- DNA trimmed QC using FastQC
- RNA untrimmed QC using FastQC
- Trimming RNA 
  - Remove Illumina adapters (TruSeq3)
  - Remove leading/trailing bases with quality <3
  - 4-base sliding window cutting when average quality <15
  - Discard reads shorter than 36bp
- RNA trimmed QC using FastQC
- DNA assembly using MegaHit
- DNA assembly QC using QUAST