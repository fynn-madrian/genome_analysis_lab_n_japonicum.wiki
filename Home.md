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
    QC1 --> ASM["Genome assembly\nFlye\n~5h / 16 cores"]
    QC3 --> POL["Assembly polishing\nPilon or DeepVariant\n~12–13h / 2–4 cores"]
    ASM --> POL
    POL --> EVAL["Assembly evaluation\nQUAST + BUSCO"]
    EVAL --> MASK["Repeat masking\nRepeatMasker\n~1.5h / 4 cores"]
    MASK --> BRAKER["Structural annotation\nBRAKER2\n~3h / 16 cores"]
    QC5 -.->|EST evidence| BRAKER
    BRAKER --> EGGNOG["Functional annotation\neggNOG-mapper\n~2h"]
    EGGNOG --> GFF["Annotated Chr3\n.gff + proteins"]

    %% ── RNA BRANCH ──
    QC5 --> MAP["RNA mapping\nHISAT2 or STAR\n~15–20 min / 8–16 cores"]
    GFF -.->|reference .gff| MAP
    MAP --> COUNT["Read counting\nfeatureCounts\n~12h total"]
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

**Legend**
- Gray — input/output data files
- Green — analysis steps
- Amber — evaluation / results
- Red — long-running jobs (submit as batch on UPPMAX)
- Dashed arrows — file dependencies between branches

time checkpoint (appendix)

data management plan
