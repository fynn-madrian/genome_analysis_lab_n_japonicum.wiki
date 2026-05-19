# Workflow
The exact details and code are linked in the respective sections. This section mainly covers the workflow, important parameters and discusses results. The steps are in chronological order.

## Quality Control
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/quality_assesment.sh)
ran fastqc for all reads, good results

## Trimmomatic
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/trim_illumina.sh)
trimmed all reads, still fine results

## Genome assembly
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/flye_assembly.sh)
The flye assembler was used to assemble the genome from NanoPore long reads for chromosome 3. The genome size specified for the function call was estimated as 1/13 of the full genome size (assuming roughly equal size for each of the 13 chromosomes).

## Assembly polishing
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/polish_assembly.sh)
To polish the genome assembly produced by flye, pilon was used in conjunction with the trimmed illumina short reads as they offer higher accuracy. Before running pilon, the reads need to be mapped. [Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/sequence_mapping.sh)


## Assembly evaluation
[Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/evaluate_assembly.sh)
To evaluate the quality of the polished assembly, both BUSCO and Quast were used.
Quast:All statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs).

Assembly                    pilon
# contigs (>= 0 bp)         56
# contigs (>= 1000 bp)      55
# contigs (>= 5000 bp)      49
# contigs (>= 10000 bp)     47
# contigs (>= 25000 bp)     34
# contigs (>= 50000 bp)     23
Total length (>= 0 bp)      13265201
Total length (>= 1000 bp)   13264559
Total length (>= 5000 bp)   13245949
Total length (>= 10000 bp)  13230988
Total length (>= 25000 bp)  13008854
Total length (>= 50000 bp)  12632607
# contigs                   56
Largest contig              3467081
Total length                13265201
GC (%)                      41.83
N50                         1084944
N90                         176064
auN                         1527174.4
L50                         4
L90                         14
# N's per 100 kbp           0.00


Busco:
not really relevant because we only have CHR 3
# The lineage dataset is: eukaryota_odb12 (Creation date: 2025-07-01, number of genomes: 456, number of BUSCOs: 129)
# Summarized benchmarking in BUSCO notation for file /home/fynn/genome_project/data/genome_assembly/pilon/pilon.fasta
# BUSCO was run in mode: euk_genome_min
# Gene predictor used: miniprot

	***** Results: *****

	C:6.2%[S:5.4%,D:0.8%],F:0.0%,M:93.8%,n:129,E:12.5%
	8	Complete BUSCOs (C)	(of which 1 contain internal stop codons)
	7	Complete and single-copy BUSCOs (S)
	1	Complete and duplicated BUSCOs (D)
	0	Fragmented BUSCOs (F)
	121	Missing BUSCOs (M)
	129	Total BUSCO groups searched

Assembly Statistics:
	56	Number of scaffolds
	56	Number of contigs
	13265201	Total length
	0.000%	Percent gaps
	1 MB	Scaffold N50
	1 MB	Contigs N50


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
JCVI was used to compare the chr3 to the genome of another related species (C. XX). After converting the fasta files to the appropriate format, we can do an initial plot:
making some stylization adjustments and choosing a better suited plot shows:


almost all the genes in n. japonicum map to XX Chromosome on C XX
this suggests that this is the equivalent of chr 3 here
only one small outlier, might be ERROR



## Results
TODO: plots, discussion and comparison