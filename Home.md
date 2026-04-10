Chromosome-level genomeassembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses

Goal:
assemble and annotate part of the genome (chromosome 3)
expression analysis in different heat related conditions
identify duplicates

How was data/tissues gathered

Methods/Tools:
## Project Plan – *Niphotrichum japonicum* Chr3

```mermaid
flowchart TD
    %% ── INPUT DATA ──
    NP["Nanopore reads\n(Chr3 DNA, .fastq.gz)"]
    IL["Illumina reads\n(Chr3 DNA, .fastq.gz)"]
    RNA["RNA-seq reads\n(heat stress transcriptome, .fastq.gz)"]

    %% ── QC & PREPROCESSING ──
    NP --> QC1["Quality control\nFastQC"]
    IL --> QC2["Quality control\nFastQC"]
    IL --> TRIM["Trimming\nTrimmomatic"]
    TRIM --> QC3["QC trimmed reads\nFastQC"]
    RNA --> QC4["Quality control\nFastQC"]
    RNA --> TRIM2["Trimming\nTrimmomatic"]
    TRIM2 --> QC5["QC trimmed reads\nFastQC"]

    %% ── GENOME BRANCH ──
    QC1 --> ASM["Genome assembly\nFlye"]
    QC3 --> POL["Assembly polishing\nPilon"]
    ASM --> POL
    POL --> EVAL["Assembly evaluation\nQUAST + BUSCO"]
    EVAL --> MASK["Repeat masking\nRepeatMasker"]
    MASK --> BRAKER["Structural annotation\nBRAKER2"]

    BRAKER --> EGGNOG["Functional annotation\neggNOG-mapper"]
    EGGNOG --> GFF["Annotated Chr3\n.gff"]

    %% ── RNA BRANCH ──
    QC5 --> MAP["RNA mapping\nSTAR"]
    GFF -.->|reference .gff| MAP
    MAP --> COUNT["Read counting\nfeatureCounts"]
    GFF -.->|reference .gff| COUNT
    COUNT --> DE["Differential expression\nDESeq2 (R)"]

    %% ── STYLING ──
    classDef data fill:#e8e6e0,stroke:#888,color:#2c2c2a
    classDef basic fill:#1D9E75,stroke:#0F6E56,color:#fff
    classDef eval fill:#BA7517,stroke:#854F0B,color:#fff
    classDef slow fill:#993C1D,stroke:#712B13,color:#fff

    class NP,IL,RNA,GFF data
    class QC1,QC2,QC3,QC4,QC5,TRIM,TRIM2,MASK,BRAKER,EGGNOG,MAP,COUNT basic
    class EVAL,DE eval
    class ASM,POL slow
```

## Tools used and time estimates

| Software | Analysis | Input | Output | Duration | Deadline |
|------|---------|-------|--------|----------|----------|
| FastQC  | Reads Quality Control | Raw reads (RNA-seq, Illumina, Nanopore) | Quality Metrics | 20 min | Apr 13 |
|------|---------|-------|--------|----------|----------|
| Trimmomatic | Reads trimming | Raw reads (RNA-seq, Illumina) | Trimmed reads | 2h | Apr 13 |
|------|---------|-------|--------|----------|----------|
| FastQC | Trimmed Quality Control | Trimmed reads (RNA-seq, Illumina) | Quality Metrics | 20 min | Apr 13 |
|------|---------|-------|--------|----------|----------|
| Flye | Genome assembly | long reads | assembled genome | 5h | Apr 14 |
|------|---------|-------|--------|----------|----------|
| Pilon | Assembly polishing | assembled genome | polished assembled genome | 12h | Apr 15 |
|------|---------|-------|--------|----------|----------|
| QUAST + BUSCO | Assembly evaluation | polished assembled genome | evaluation metrics | 30 mins | Apr 15 |
|------|---------|-------|--------|----------|----------|
| RepeatMasker | Repeat masking | polished assembled genome | polished assembled genome (masked) | 2h | Apr 17 |
|------|---------|-------|--------|----------|----------|
| BRAKER2 | Structural annotation |  |  | 3h | Apr 18 |
|------|---------|-------|--------|----------|----------|
| eggNOG-mapper | Functional annotation |  |  | 2h | Apr 19 |
|------|---------|-------|--------|----------|----------|
| STAR | RNA mapping |  |  | 15 min | Apr 19 |
|------|---------|-------|--------|----------|----------|
| featureCounts | Read counting |  |  | 12h | Apr 22 |
|------|---------|-------|--------|----------|----------|
| Differential expression | DESeq2 (R) | Differential expression |  |  | 30 min | Apr 22 |



data management plan (folder structure)
