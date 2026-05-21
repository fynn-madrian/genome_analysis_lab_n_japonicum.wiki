## Questions for grade 4

# Reads quality control
1. How is the quality of your data?
FastQC reports very good quality for Illumina Reads for Chr3. The RNA-reads seems to have some issues with Per base sequence content and Sequence Duplication Levels. Overall, data quality seems to be good.
![Example Quality DNA](assets/image_qc_dna.png)
![Example Quality RNA](assets/image_qc_rna.png)

2. What can generate the “fails” in FastQC that you observe in your data? Can these
cause any problems during subsequent analyses?
The fails shown here could be due to a number of reasons, but since they only appear in the RNA reads, it is likely that FastQC is simply more optimized towards DNA reads and report an issue when in reality this won't cause any problems in further analyses.

# Reads preprocessing
3. How many reads have been discarded after trimming?
Input Read Pairs: 20979851 Both Surviving: 20736932 (98.84%) Forward Only Surviving: 148104 (0.71%) Reverse Only Surviving: 88038 (0.42%) Dropped: 6777 (0.03%)

On RNA: dropped between 28000 and 38000 (0.13% and 0.17%)
Overall, very few reads were trimmed, which aligns with the already very good quality of the data

4. How can this affect your future analyses and results?
Very few datapoints were discarded, so likely minimal impact on results. Removing adapter sequences should however improve overall reliability

5. How is the quality of your data after trimming?
Trimming seems to have slightly improved quality, but as the data was already pretty good before trimming, nothing too drastic.
6. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?
LEADING:3 \
  TRAILING:3 \
  SLIDINGWINDOW:4:15 \
  MINLEN:36
  Standard Parameters given in usage example. Quality already good so no need for specific changes to parameters
# Genome and Metagenome Assembly
7. What information can you get from the plots and reports given by the assembler (if
you get any)?
Flye provided metrics and logs for multiple steps, but no plots
contig info, stderr

8. What intermediate steps generate informative output about the assembly?
assembly, consensus, repeat, contigs, and polishing
9. How many contigs do you expect? How many do you obtain?
Maybe around 20-30, given that even with long reads we probably will not be able to fully reassemble the chromosome without gaps.
Checking the output, we actually got 56 contigs, which is more than originally expected. The genome might be particularly repeat heavy?

10. Do you expect the same result between different assemblers, for the same data? If
you tried different assemblers, what differences do you see in the result, and why do you
think that is?
Did not try multiple assemblers, would expect slightly different results due to different internal parameters/methods chosen between them
11. What are the k-mers? What are the problems and benefits of choosing a small or a
large k-mer?
Small substrings used to assemble the genome. K-mer size is a tradeoff between specificity and sensitivity and should be picked based on the data presented
12. Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
Flye does not need prior error correction as it automatically includes this step. " Flye automatically detects chimeric reads or reads with low quality ends."
TODO: How/what?

# Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have
caused the differences?
I have more indivual contigs than the reference genome assembled in the paper. This is likely due to the fact that they performed the assembly with additional HI-C, which drastically improves results


14. Do you think your assembly is better/worse than the public one?
My assembly is worse than the public one

# Annotation

15. What types of features are detected by the software? Would you trust the prediction
of some features over others and why?
The

16. How can you evaluate the quality of the obtained functional annotation?

17. How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
1649
# Mapping
19. What percentage of your reads map back to your contigs? Why do you think that is?
7.96% overall alignment rate (which is what we expect with just chr3, 1/13th)

20. What do you interpret from your read coverage differences across the genome?
different expression accross chr3
21. Do you see big differences between replicates?
-> TODO, deseq2
# Read counting
22. What is the distribution of the counts per gene (plot a histogram of read counts per
gene)? Are most genes expressed? How many counts would indicate that a gene is
expressed?
TODO
# Expression analyses
23. If your expression results differ from those in the published article, why could it be?
different methods -> different assembly, only used chr3
24. How do the different samples and replicates cluster together?
25. How did you sort your differential expression results? Why?
26. Do you need a normalization step? What would you normalize against? Does DESeq
do it? DESeq includes a normalization step, thus input data should not be normalized. If we were to do this step manually, I would normalize #TODO

27. What would you do to increase the statistical power of your expression analysis?
More data, better data, maybe try another temperature setting?