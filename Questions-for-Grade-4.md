## Questions for grade 4

# Reads quality control
1. How is the quality of your data?
FastQC reports very good quality for Illumina Reads for Chr3. FastQC on Nanopore?
RNA reads report fails for "Per base sequence content" and "Sequence Duplication Levels"
2. What can generate the “fails” in FastQC that you observe in your data? Can these
cause any problems during subsequent analyses?
# Reads preprocessing
3. How many reads have been discarded after trimming?
Input Read Pairs: 20979851 Both Surviving: 20736932 (98.84%) Forward Only Surviving: 148104 (0.71%) Reverse Only Surviving: 88038 (0.42%) Dropped: 6777 (0.03%)
!ONLY FROM ILLUMINA CHR3

On RNA: dropped between 28000 and 38000 (0.13% and 0.17%)


4. How can this affect your future analyses and results?
Might have removed too much/not enough
5. How is the quality of your data after trimming?
Still very good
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

10. Do you expect the same result between different assemblers, for the same data? If
you tried different assemblers, what differences do you see in the result, and why do you
think that is?
did not try multiple assemblers, would expect slightly different results due to different internal parameters/methods chosen
11. What are the k-mers? What are the problems and benefits of choosing a small or a
large k-mer?
small substrings used to assemble the genome, pros/cons:
12. Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
Flye does not need prior error correction as it automatically includes this step. " Flye automatically detects chimeric reads or reads with low quality ends."
TODO: How/what?
# Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have
caused the differences?
Did not compare to public reference? #TODO


14. Do you think your assembly is better/worse than the public one?
Annotation

TODO: assembly evaluation

15. What types of features are detected by the software? Would you trust the prediction
of some features over others and why?
16. How can you evaluate the quality of the obtained functional annotation?
17. How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?
18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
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