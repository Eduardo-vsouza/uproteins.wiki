There are some files that are required as input to run the pipeline, and some that are optional but recommended.
  ### Mandatory:
  Genome sequence (fasta)\
  gtf and gff3 annotation files (if using RNA-Seq data)\
  Proteome (fasta)\
  Mass spectrometry data from label-free experiments (mzML)
  ### Optional
  RNA-Seq reads (fastq) - necessary if generating custom databases using the transcriptome (recommended)\
  16s rRNA sequence (fasta) - used to check for the presence of Shine-Dalgarno sequences upstream from each smORF. Important for more accurate start codon inference.
  