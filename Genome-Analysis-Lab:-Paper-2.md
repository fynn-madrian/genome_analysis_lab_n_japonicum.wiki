# Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses

## Goal:
Use the raw read data provided to assemble and annotate part of the genome.
Paired with the transcriptomic data gathered under different heat related conditions, identify relevant genes.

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

    %% ── TRINITY BRANCH ──
    QC5 --> TRIN["RNA assembly\nTrinity"]
    TRIN --> TRIN_OUT["Assembled transcripts\nunigenes .fasta"]
    TRIN_OUT -.->|EST evidence| BRAKER

    %% ── GENOME BRANCH ──
    QC1 --> ASM["Genome assembly\nFlye"]
    QC3 --> POL["Assembly polishing\nPilon"]
    ASM --> POL
    POL --> EVAL["Assembly evaluation\nQUAST + BUSCO"]
    EVAL --> MASK["Repeat masking\nRepeatMasker"]
    MASK --> BRAKER["Structural annotation\nBRAKER"]


    %% ── ANNOTATION ──
    BRAKER --> EGGNOG["Functional annotation\neggNOG-mapper"]
    EGGNOG --> GFF["Annotated Chr3\n.gff"]

    %% ── RNA MAPPING BRANCH ──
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

    class NP,IL,RNA,GFF,TRIN_OUT data
    class QC1,QC2,QC3,QC4,QC5,TRIM,TRIM2,MASK,BRAKER,EGGNOG,MAP,COUNT,TRIN basic
    class EVAL,DE eval
    class ASM,POL slow
```

## Tools used and time estimates

| Software | Analysis | Input | Output | Duration | Deadline |
|----------|----------|-------|--------|----------|----------|
| FastQC | Quality control | Raw reads (RNA-seq, Illumina, Nanopore) | Quality reports | 20 min | Apr 13 |
| Trimmomatic | Read trimming | Raw reads (RNA-seq, Illumina) | Trimmed reads | 2h | Apr 13 |
| FastQC | Quality control (post-trim) | Trimmed reads (RNA-seq, Illumina) | Quality reports | 20 min | Apr 13 |
| Flye | Genome assembly | Nanopore reads | Draft assembly | 5h | Apr 15 |
| Pilon | Assembly polishing | Draft assembly + Illumina reads | Polished assembly | 12h | Apr 21 |
| QUAST + BUSCO | Assembly evaluation | Polished assembly | Assembly quality metrics | 30 min | Apr 21 |
| Trinity | RNA assembly | Trimmed RNA-seq reads | Assembled transcripts | 6h | Apr 21 |
| RepeatMasker | Repeat masking | Polished assembly | Masked assembly | 2h | Apr 24 |
| BRAKER | Structural annotation | Masked assembly + Trinity transcripts | Gene prdictions | 3h | Apr 28 |
| eggNOG-mapper | Functional annotation | Predicted proteins from BRAKER | Annotated gene functions | 2h | Apr 28 |
| STAR | RNA-seq mapping | Trimmed RNA-seq reads + gene annotation | Aligned reads | ~12h combined with featureCounts | May 11 |
| featureCounts | Read counting | Aligned reads + gene annotation | Read count matrix | (included in STAR estimate above) | May 19 |
| DESeq2 (R) | Differential expression analysis | Read count matrix + sample metadata | DE genes, plots | 30 min | May 19 |

## Data management plan
note: data not stored in home directory due to size limitations

```
project/
├── data/
│   ├── metadata/
│   │   └── sample_information.csv
│   ├── raw/
│   │   ├── genomics_chr3_data/        # soft links to UPPMAX project folder
│   │   └── transcriptomic_data/       # soft links to UPPMAX project folder
│   └── processed/
│       ├── trimmed/
│       ├── assembled/
│       │   ├── genome/
│       │   └── transcriptome/
│       ├── polished/
│       └── annotated/
├── analyses/
│   ├── 01_preprocessing/
│   │   ├── fastqc_raw/
│   │   └── fastqc_trimmed/
│   ├── 02_genome_assembly/
│   │   └── flye/
│   ├── 03_polishing/
│   │   └── pilon/
│   ├── 04_assembly_evaluation/
│   │   ├── quast/
│   │   └── busco/
│   ├── 05_repeat_masking/
│   │   └── repeatmasker/
│   ├── 06_rna_assembly/
│   │   └── trinity/
│   ├── 07_annotation/
│   │   ├── braker/
│   │   └── eggnog/
│   ├── 08_rna_mapping/
│   │   └── star/
│   ├── 09_read_counting/
│   │   └── featurecounts/
│   ├── 10_differential_expression/
│   │   └── deseq2/
│   └── logs/
└── scripts/
```