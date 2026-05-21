# Workflow
The exact details and code are linked in the respective sections. This section mainly covers the workflow, important parameters and discusses results. The steps are listed in the order they were performed.

## Introduction


## Quality Control
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/quality_assesment.sh)<br>
Before starting with the analysis it is important to get an understanding of the data. To assess initial data quality, FastQC was run on all the illumina reads, including the RNA-reads. The reads for Chr03 show very good quality, passing almost all the presented categories.
![Example Quality DNA](assets/image_qc_dna.png)

For the RNA-reads, the overall quality of the reads seems to also be very good, however these two categories show up as fails in the overview:
Per base sequence content and Sequence Duplication Levels.
Looking into it further, these seem to be expected artifacts for RNA reads as there is a bias early in the sequence
![Example Quality RNA](assets/image_qc_rna.png)


## Trimmomatic
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/trim_illumina.sh)<br>
Raw sequencing reads contain adapter contamination from library preparation and stretches of low-quality bases which could cause issues further into the analysis. To prevent this, these contaminations need to be trimmed before continuing. To do so, Trimmomatic was used with the same parameters specified in the provided documentation. Rerunning the quality control after trimmming shows a slight improvement to the sequence quality, but since the quality was already pretty good, nothing major has changed. Checking the output logs also shows that only a small amount was trimmed off the data.

Input Read Pairs: 20979851 Both Surviving: 20736932 (98.84%) Forward Only Surviving: 148104 (0.71%) Reverse Only Surviving: 88038 (0.42%) Dropped: 6777 (0.03%)

On RNA: dropped between 28000 and 38000 (0.13% and 0.17%)
Overall, very few reads were trimmed, which aligns with the already very good quality of the data


## Genome assembly
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/flye_assembly.sh)<br>
The goal of genome assembly is to reconstruct the original chromosome sequence from the sequencing reads, which on their own are just short fragments without context. The Flye assembler was used to assemble the genome from NanoPore long reads for chromosome 3, since long reads are better suited for resolving repetitive regions and producing contiguous assemblies than short reads alone. The genome size specified for the function call was estimated as 1/13 of the full genome size (assuming roughly equal size for each of the 13 chromosomes), which was around 14mbp. The actual size of the assembled genome ended up as 13,239,993bp, made up of 56 contigs.

## Assembly polishing
[Sequence Mapping](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/sequence_mapping.sh)<br>
The Flye assembly was built from Nanopore long reads, which give good overall structure but lower per-base accuracy. Illumina short reads are the opposite — high base accuracy, limited ability to span repeats. Polishing combines the two by using the short reads to correct sequence errors in the long-read assembly without disturbing its structure. First, the sequences are aligned to the assembly to find the corresponding location within the assembly using BWA. Then, Pilon scans the assembly base by base and corrects positions where the short reads consistently support a different sequence, fixing SNPs and small indels in the process.

[Assembly Polishing](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/polish_assembly.sh)<br>
Across the 13,239,993 bp assembly, Pilon confirmed 92.0% of bases as unchanged and applied 140,368 correction events: 79,993 SNPs, 42,001 small insertions totaling 46,566 bp, and 18,374 small deletions totaling 22,168 bp. In total, around 148,727 bases (~1.12% of the assembly) were modified. Mean short-read coverage across the assembly was 310×.

| Metric | Value |
|---|---|
| Assembly size | 13,239,993 bp |
| SNPs corrected | 79,993 |
| Small insertions | 42,001 (46,566 bp) |
| Small deletions | 18,374 (22,168 bp) |
| Total correction events | 140,368 |
| Total bases changed | 148,727 |
| Fraction of assembly changed | 1.12% |
| Bases confirmed unchanged | 12,180,346 (92.0%) |

These corrections improve the quality of the assembly and will lead to better results from the structural annotation.

## Assembly evaluation
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/evaluate_assembly.sh)<br>
To evaluate the quality of the polished assembly, both BUSCO and QUAST were used.

### QUAST
QUAST reports general assembly statistics such as contig counts and N50, while BUSCO checks for the presence of conserved single-copy genes expected to be in the genome.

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

### BUSCO
Busco checks the assembly for genes that are supposed to be present based on related sequences. This evaluation shows that around 93.8% of expected BUSCO genes were not found. The issue is that for the analysis we are doing, this evaluation is not really all that useful since we only assemble Chr03, which will only contain a small subsection of the genes the tool is looking for.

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
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/rna_mapping.sh)<br>
BRAKER predicts gene structures more accurately when provided with evidence of
which genome regions are actually transcribed. The RNA-seq reads were mapped to
the polished assembly with HISAT2 to provide BRAKER with transcript-level evidence. The result is a bam file showing where the RNA reads map on the assembled genome. HISAT2 reported an overall alignment rate of 7.96%. This is consistent with expectations: the RNA-seq reads come from the entire transcriptome, but were aligned against only chromosome 3 (~1/13 of the full genome). The expected mapping rate is therefore around 7.7% (1/13), matching with the observed 7.96%.

## Repeat masking
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/repeatmasker.sh)<br>
Repeat Masking was used to mask out repeating sections of the genome to make annotation easier. Bryophyta was specified and masking was set to soft.
RepeatMasker requires a library to compare against. Using the built-in tool to find a fitting reference, Bryophyta was specified to check against. The corresponding partition of the DFam library was manually added. However, the Bryophyta partition contained no lineage-specific repeat families, so only the general repeat library was applied. This is a known limitation for less-studied lineages and means some lineage-specific repeats may remain unmasked.

## Structural annotation
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/structural_annotation.sh)<br>
Structural annotation identifies where genes are located in the assembly and defines their exon-intron structure, turning the raw sequence into something usable for further analysis. BRAKER3 was used for structural annotation, with softmasking specified and the HISAT2 RNA-seq alignments supplied as additional evidence. The masking tells BRAKER to avoid predicting genes in repetitive regions, and the RNA evidence anchors predictions to regions that are actually expressed.

The output shows that 2,422 genes were found in the assembly of chromosome 3. The original paper reports 26,898 genes in the full genome (would expect around 2,000 genes per chr, so this checks out)

## Functional annotation
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/functional_annotation.sh)<br>
The structural annotation predicts gene locations, but no information about their function. Functional annotation fills this in by comparing the predicted proteins against a database of known orthologous groups.

eggnog-mapper was used for functional annotation, given the database and the annotated proteins from BRAKER. Of the 2,935 predicted proteins, 1,649 received an eggNOG hit, which provides an orthologous group assignment along with GO terms, KEGG pathways, and PFAM domains where available.

## Read counting
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/feature_counts.sh)<br>
In order to run differential expression analysis, the transcriptomic data is first mapped against a reference genome. Then the featureCounts tool is used to get a count of how often each respective gene is expressed. When running the tool, flags were specified to set it to paired end mode. Looking at the output shows that only 6.3% of the sequences were mapped to the assembly (which is what we would expect given we have the full spectrum of expressed genes being mapped to only one chromosome). The output is a count table for each gene/sample

## Differential expression analysis [Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/deseq.r)<br>
Statistical tools can be used to identify differently expressed genes from the counted features.
The DESeq2 package in R was used to perform this analysis on the samples collected under different heat conditions. The determined genes show potential candidates for the increased heat resistance in *N. japonicum*. Running the analysis yields the magnitude of the expression difference between conditions and a p-value testing whether that change is statistically significant.
The genes we are interested in need both a low p-value (< 0.05) and a sufficiently large effect size
(|log2FC| > 1), which means that it both very differently expressed between the samples and that this difference is statistically significant.

A Principal Component Analysis (PCA) was performed on the variance-stabilised counts as an additional check before running DESeq2. The goal is to confirm that replicates of the same condition cluster together, meaning the treatment is the dominant source of variation in the data.

![PCA](assets/PCA.png)

PC1 (68% variance) cleanly separates Heat from Control. One Control sits apart from the other two on PC2 (19% variance), but since this within-group spread is orthogonal to the treatment axis it does not affect the analysis.

![Volcano Plot](assets/volcano.png)

The volcano plot summarises the full differential expression result, with each
point representing one gene. The x-axis shows log2 fold change (positive =
up-regulated under heat, negative = down-regulated) and the y-axis shows
-log10(padj), so the most statistically significant genes appear toward the
top. Dashed lines mark the significance thresholds (padj < 0.05 and
|log2FC| > 1); points in the upper-left and upper-right corners are the
genes meeting both criteria. In total, 174 genes were significantly
up-regulated and 207 down-regulated under heat stress. Among the most
strongly induced genes are HSP70 and HSP60, two genes from the Heat-Shock-Protein Family.
(Some More Information on Relevant Genes)
(Table of top genes)

[Upregulated Genes](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/DESeq/DEGs_up_annotated.tsv)<br>
[Downregulated Genes](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/DESeq/DEGs_down_annotated.tsv)<br>


## Extra: Synteny analysis
[Link to Code](https://github.com/fynn-madrian/genome_analysis_lab_n_japonicum/blob/main/jcvi.txt)<br>
JCVI was used to compare the chr3 to the genome of another related species (C. XX). After converting the fasta files to the appropriate format, we can do an initial plot:
making some stylization adjustments and choosing a better suited plot shows:


almost all the genes in *N. japonicum* map to XX Chromosome on C XX
this suggests that this is the equivalent of chr 3 here
only one small outlier, might be ERROR

## Conclusion

A polished 13.2 Mb assembly of *N. japonicum* chromosome 3 was produced and
annotated, yielding 2,422 predicted genes. Differential expression analysis
identified 381 DEGs (174 up, 207 down) under heat stress, with HSP70 and
HSP60 among the most strongly induced.

## References

Zhou X, Peng T, Zeng Y, Cai Y, Zuo Q, Zhang L, Dong S and Liu Y (2023) Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Front. Plant Sci. 14:1271357. doi: 10.3389/fpls.2023.1271357

Andrews, S. (2010). FastQC: a quality control tool for high throughput
sequence data. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

Anthony M. Bolger, Marc Lohse, Bjoern Usadel, Trimmomatic: a flexible trimmer for Illumina sequence data, Bioinformatics, Volume 30, Issue 15, August 2014, Pages 2114–2120, https://doi.org/10.1093/bioinformatics/btu170

Kolmogorov, M., Yuan, J., Lin, Y. et al. Assembly of long, error-prone reads using repeat graphs. Nat Biotechnol 37, 540–546 (2019). https://doi.org/10.1038/s41587-019-0072-8

Li, H. (2013). Aligning sequence reads, clone sequences and assembly contigs
with BWA-MEM. *arXiv*. https://arxiv.org/abs/1303.3997

Walker BJ, Abeel T, Shea T, Priest M, Abouelliel A, et al. (2014) Pilon: An Integrated Tool for Comprehensive Microbial Variant Detection and Genome Assembly Improvement. PLOS ONE 9(11): e112963. https://doi.org/10.1371/journal.pone.0112963

Alexey Gurevich, Vladislav Saveliev, Nikolay Vyahhi, Glenn Tesler, QUAST: quality assessment tool for genome assemblies, Bioinformatics, Volume 29, Issue 8, April 2013, Pages 1072–1075, https://doi.org/10.1093/bioinformatics/btt086

Felipe A. Simão, Robert M. Waterhouse, Panagiotis Ioannidis, Evgenia V. Kriventseva, Evgeny M. Zdobnov, BUSCO: assessing genome assembly and annotation completeness with single-copy orthologs, Bioinformatics, Volume 31, Issue 19, October 2015, Pages 3210–3212, https://doi.org/10.1093/bioinformatics/btv351

Smit, AFA, Hubley, R & Green, P. RepeatMasker Open-4.0.
2013-2015 <http://www.repeatmasker.org>.

Kim, D., Paggi, J.M., Park, C. et al. Graph-based genome alignment and genotyping with HISAT2 and HISAT-genotype. Nat Biotechnol 37, 907–915 (2019). https://doi.org/10.1038/s41587-019-0201-4

Stanke, M., Diekhans, M., Baertsch, R. and Haussler, D. (2008). Using native and syntenically mapped cDNA alignments to improve de novo gene finding. Bioinformatics, doi: 10.1093/bioinformatics/btn013.

Stanke. M., Schöffmann, O., Morgenstern, B. and Waack, S. (2006). Gene prediction in eukaryotes with a generalized hidden Markov model that uses hints from external sources. BMC Bioinformatics 7, 62.

Gabriel, L., Bruna, T., Hoff, K. J., Borodovsky, M., Stanke, M. (2021) TSEBRA: transcript selector for BRAKER. BMC Bioinformatics 22, 1-12.

eggNOG-mapper v2: functional annotation, orthology assignments, and domain
prediction at the metagenomic scale. Carlos P. Cantalapiedra,
Ana Hernandez-Plaza, Ivica Letunic, Peer Bork, Jaime Huerta-Cepas. 2021.
Molecular Biology and Evolution, msab293, https://doi.org/10.1093/molbev/msab293

eggNOG 5.0: a hierarchical, functionally and phylogenetically annotated
orthology resource based on 5090 organisms and 2502 viruses. Jaime
Huerta-Cepas, Damian Szklarczyk, Davide Heller, Ana Hernández-Plaza, Sofia
K Forslund, Helen Cook, Daniel R Mende, Ivica Letunic, Thomas Rattei, Lars
J Jensen, Christian von Mering, Peer Bork Nucleic Acids Res. 2019 Jan 8;
47(Database issue): D309–D314. doi: 10.1093/nar/gky1085

Tang et al. (2024) JCVI: A Versatile Toolkit for Comparative Genomics Analysis

Liao Y, Smyth GK, Shi W. featureCounts: an efficient general purpose program for assigning sequence reads to genomic features. Bioinformatics. 2014 Apr 1;30(7):923-30. doi: 10.1093/bioinformatics/btt656. Epub 2013 Nov 13. PMID: 24227677.

Love, M.I., Huber, W., Anders, S. Moderated estimation of fold change and dispersion for RNA-seq data
  with DESeq2 Genome Biology 15(12):550 (2014)