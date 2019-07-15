## Introduction 
Here with the aim of characterizing the transcriptome involved in cold acclimation in Picea abies (Norway spruce), we performed RNA-Sequencing analysis from needles and roots subjected to cold treatments through a chilling progression (5°C) until 10 days at freeze temperature (-5°C) and a regulatory network was constructed. 


***
## Preprocessing

Reads preprocessing and quality assessment of raw data was performed as in Delhomme et. al. (2014) following the standard guidelines using FastQC for quality control and SortmeRNA-2.0 to filter RNA contaminants (Kopylova et al., 2012). Trimmomatic-0.022 (Bolger et al., 2014) was used for trimming and adapter removal and STAR for read alignments (Dobin et al., 2013). To summarize read counts per transcript and obtain count data we used HTSeq (Anders et al., 2015)

 
## Differential Expression Analysis

For differential expression analysis and to obtain normalized variance stabilizing transformation (VST) expression values  DESeq2-1.16.1 package (Love et al., 2014) was used. To avoid shrinkage effect for differential expression analysis first foreach analyzed tissue by means of PCA analysis the variance between replicates was analyzed and potential outliers identified. For Needles were for each condition there are five biological replicates and in total six samples were considered outliers. For Roots none of the samples was considered as outliers. For Arabidopsis leaves samples two were considered outliers. For reproducibility of these results scripts are available [here](https://github.com/avergro/Spruce-cold-stress)

For all the tissues to analyze the expression profiles by heatmaps or line plots with SD error bars all the samples were used.

## Regulatory network 

We performed a regulatory network analysis combining co-expression and promoter motif analysis of all identified cold responsive genes (COR) genes. 
We got the co-expression values between all the identified COR genes and identified TF from Norway spruce.
For network co-expresion analysis all needles and roots spruce data were normalized together following the same followed steps to analyze needles and roots by separate. Then, Spearman correlation values were obtained between 6729 DEGs including 290 TFs and 6439 COR targets genes were filtered by corrected FDR P-values < 0.01 and correlation values > 0.8. 

_#Filtering correlations by Spearman and corrected Pvalues_

`perl FILTER_by_cor_and_ajust_pvule.pl 0.5 0.01 input_file > output_file`


Start codon upstream regions of Norway spruce gene models were obtained from the FTP web site available in ConGenIE. 
In total 37.621 upstream regions were analyzed including high and medium confidence gene models from Norway spruce.  

_#preparing the sequences for promoter motif analysis_
_#input file is including promoters sequences for all analyzed genes_

`perl unjustify.pl input_file > output_file.fa.prepared`

Then, sequences were dropped all of them at the same lengths (1 Kb) using a Perl script. 

_#Triming promoters sequences (1 Kb)_
 
`perl Triming_promoters_lengths.pl > output_1Kb_upstream`

Genes with upstream regions shorter than 1Kb were excluded of the analysis.  

Counts of the different analyzed motifs in the promoter regions were obtained with the stand-alone version of PatMatch (Yan et al., 2005). Then, confidence intervals (CI) for each consensus motif were obtained and thereby over-representations were defined. A motif was considered over-represented in a target gene promoter if was present in a upstream region more than the respective CI upper bound (Chawade et al., 2007). 
A regulatory interaction in our network was obtained by the combination of a co-expression data and over-representation of binding motifs. So, if a pair TF-Target gene overcome a correlation threshold and the target gene has an over-representation of the motif, which recognize the TF in the promoter, then these TF-Target gene pair make up a regulatory interaction in our regulatory network. Regulatory interactions between TF was allowed. So if a TF has over-represented cold response Cis elements in the promoter and also has co-expression values > 0.8 both TFs form a regulatory interaction.
 


## References
Anders S, Pyl PT, Huber W (2015) HTSeq--a Python framework to work with high-throughput sequencing data. Bioinformatics 31: 166-169

Bolger AM, Lohse M, Usadel B (2014) Trimmomatic: a flexible trimmer for Illumina sequence data. Bioinformatics 30: 2114-2120

Chawade A, Brautigam M, Lindlof A, Olsson O, Olsson B (2007) Putative cold acclimation pathways in Arabidopsis thaliana identified by a combined analysis of mRNA co-expression patterns, promoter motifs and transcription factors. Bmc Genomics 8(1):304. 

Delhomme et. al. (2014) Guidelines for RNA-Seq data analysis. EpyGeneSys Protocol (prot 67). https://http://www.epigenesys.eu/en/protocols/bio-informatics/1283-guidelines-for-rna-seq-data-analysis 

Dobin A, Davis CA, Schlesinger F, Drenkow J, Zaleski C, Jha S, Batut P, Chaisson M, Gingeras TR (2013) STAR: ultrafast universal RNA-seq aligner. Bioinformatics 29: 15-21

Kopylova E, Noe L, Touzet H (2012) SortMeRNA: fast and accurate filtering of ribosomal RNAs in metatranscriptomic data. Bioinformatics 28: 3211-3217

Levitt J (1980) Responses of plants to environmental stresses / Vol.1, Chilling, freezing and high temperature stresses, Ed 2nd ed. Academic Press, New York ; London

Love MI, Huber W, Anders S (2014) Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biol 15: 550

Yan T, Yoo D, Berardini TZ, Mueller LA, Weems DC, Weng S, Cherry JM, Rhee SY (2005) PatMatch: a program for finding patterns in peptide and nucleotide sequences. Nucleic Acids Res 33: W262-266