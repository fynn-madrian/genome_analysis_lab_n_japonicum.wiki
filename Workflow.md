# Workflow
The exact details and code are linked in the respective sections. This section mainly covers the workflow, important parameters and discusses results. The steps are listed in the order they were performed.

## Quality Control
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/quality_assesment.sh)
Before starting with the analysis it is important to get an understanding of the data. To assess initial data quality, fastQC was run on all the illumina reads, including the RNA-reads. The reads for Chr03 show very good quality, passing almost all the presented categories. For the RNA-reads, the overall quality of the reads seems to also be very good, however these two categories show up as fails in the overview:

IMAGES

## Trimmomatic
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/trim_illumina.sh)
Raw sequencing reads contain adapter contamination from library preparation and stretches of low-quality bases which could cause issues further into the analyis. To prevent this, these contaminations need to be trimmed before continuing. To do so, trimmomatic was used with default parameters. Rerunning the quality control after trimmming shows a slight improvement to the sequence quality, but since the quality was already pretty good, nothing major has changed. Checking the output logs also shows that only a small amount was trimmed off the data.

## Genome assembly
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/flye_assembly.sh)
The goal of genome assembly is to reconstruct the original chromosome sequence from the sequencing reads, which on their own are just short fragments without context. The flye assembler was used to assemble the genome from NanoPore long reads for chromosome 3, since long reads are better suited for resolving repetitive regions and producing contiguous assemblies than short reads alone. The genome size specified for the function call was estimated as 1/13 of the full genome size (assuming roughly equal size for each of the 13 chromosomes)

## Assembly polishing
[Assembly Polishing](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/polish_assembly.sh)
[Sequence Mapping](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/sequence_mapping.sh)
The assembled genome can be improved by using short reads which offer a higher base accuracy than long reads. First, the sequences are aligned to the assembly to find the corresponding location within the assembly. Then, pilon is used to improve the existing assembly with this additional information. This significantly improves the assembly quality.

## Assembly evaluation
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/evaluate_assembly.sh)
To evaluate the quality of the polished assembly, both BUSCO and Quast were used. Quast reports general assembly statistics such as contig counts and N50, while BUSCO checks for the presence of conserved single-copy genes expected to be in the genome.

| Metric | Value |
|---|---|
| # contigs (≥ 0 bp) | 56 |
| # contigs (≥ 1000 bp) | 55 |
| # contigs (≥ 5000 bp) | 49 |
| # contigs (≥ 10000 bp) | 47 |
| # contigs (≥ 25000 bp) | 34 |
| # contigs (≥ 50000 bp) | 23 |
| # contigs | 56 |
| GC (%) | 41.83 |
| N50 | 1084944 |
| N90 | 176064 |
| L50 | 4 |
| L90 | 14 |

Busco checks the assembly for genes that are supposed to be present based on related sequences. This evaluation shows that around 93.8% of the genes were not found. The issue is that for the analysis we are doing, this evaluation is not really all that useful since we only assemble Chr03, which will only contain a small subsection of the genes the tool is looking for.

**BUSCO summary:** C:6.2% [S:5.4%, D:0.8%], F:0.0%, M:93.8%, n:129, E:12.5%

| Category | Count |
|---|---|
| Complete BUSCOs (C) | 8 (1 with internal stop codons) |
| Complete and single-copy (S) | 7 |
| Complete and duplicated (D) | 1 |
| Fragmented (F) | 0 |
| Missing (M) | 121 |
| Total BUSCO groups searched | 129 |

## RNA-seq mapping
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/rna_mapping.sh)
To provide further evidence to braker in the next step, RNA was mapped to the genome.

## Repeat masking
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/repeatmasker.sh)
Repeat Masking was used to mask out repeating sections of the genome to make annotation easier. Bryphita was specified and masking was set to soft. DFam library acquired and loaded

## Structural annotation
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/structural_annotation.sh)
BRaker3 was used for structural annotation, making sure to specify softmasking and supplying the mapped RNA information as further evidence.
## Functional annotation
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/functional_annotation.sh)
eggnog-mapper was used for functional annotation, given the database and the annotated genome from braker
## Read counting
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/feature_counts.sh)
Counting features is necessary to run DE analysis. Flags were specified to set it to paired end mode. Looking at the output shows that only 6.3% of the sequences were mapped (again, only chr3)

## Differential expression analysis
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/deseq.r)
DE was run to determine genes that are differently expressed under different heatconditions, and would therefore be candidates for the increased heat resistance. The analysis takes the feature counts and runs statistical analysis to find an answer

Plotting shows:

Important genes:

Comparing this to the findings of the original paper:

## Extra: Synteny analysis
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/jcvi.txt)
JCVI was used to compare the chr3 to the genome of another related species (C. XX). After converting the fasta files to the appropriate format, we can do an initial plot:
making some stylization adjustments and choosing a better suited plot shows:


almost all the genes in n. japonicum map to XX Chromosome on C XX
this suggests that this is the equivalent of chr 3 here
only one small outlier, might be ERROR

