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
    EGGNOG --> GFF["Annotated Chr3\n.gff + proteins"]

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

| Tool | Purpose | Input | Output | Duration | Deadline |
|------|---------|-------|--------|----------|----------|
| Example tool | Does something | Raw reads | Trimmed reads | 10 min | Jan 1 |
|------|---------|-------|--------|----------|----------|
| Example tool | Does something | Raw reads | Trimmed reads | 10 min | Jan 1 |

data management plan (folder structure)
