## Introduction 
Here with the aim of characterizing the transcriptome involved in cold acclimation in Picea abies (Norway spruce), we performed RNA-Sequencing analysis from needles and roots subjected to cold treatments through a chilling progression (5°C) until 10 days at freeze temperature (-5°C) and a regulatory network was constructed. 


***
## Preprocessing

Reads preprocessing and quality assessment of raw data was performed as in Delhomme et. al. (2014) following the standard guidelines using FastQC for quality control and SortmeRNA-2.0 to filter RNA contaminants (Kopylova et al., 2012). Trimmomatic-0.022 (Bolger et al., 2014) was used for trimming and adapter removal and STAR for read alignments (Dobin et al., 2013). To summarize read counts per transcript and obtain count data we used HTSeq (Anders et al., 2015) and to identify candidate genes that were differentially expressed and to obtain variance stabilizing transformation (VST) normalized expression values we used DESeq2-1.16.1 package (Love et al., 2014).

 
## Differential Expression Analysis

For network co-expresion analysis all needles and roots spruce data were normalized together following the same followed steps to analyze needles and roots by separate. Then, Spearman correlation values were obtained and filtered by corrected P-value and correlation values.

## References
Anders S, Pyl PT, Huber W (2015) HTSeq--a Python framework to work with high-throughput sequencing data. Bioinformatics 31: 166-169

Bolger AM, Lohse M, Usadel B (2014) Trimmomatic: a flexible trimmer for Illumina sequence data. Bioinformatics 30: 2114-2120

Delhomme et. al. (2014) Guidelines for RNA-Seq data analysis. EpyGeneSys Protocol (prot 67). https://http://www.epigenesys.eu/en/protocols/bio-informatics/1283-guidelines-for-rna-seq-data-analysis 

Dobin A, Davis CA, Schlesinger F, Drenkow J, Zaleski C, Jha S, Batut P, Chaisson M, Gingeras TR (2013) STAR: ultrafast universal RNA-seq aligner. Bioinformatics 29: 15-21

Kopylova E, Noe L, Touzet H (2012) SortMeRNA: fast and accurate filtering of ribosomal RNAs in metatranscriptomic data. Bioinformatics 28: 3211-3217

Levitt J (1980) Responses of plants to environmental stresses / Vol.1, Chilling, freezing and high temperature stresses, Ed 2nd ed. Academic Press, New York ; London

Love MI, Huber W, Anders S (2014) Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biol 15: 550