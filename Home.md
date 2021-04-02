# SNPiR-Python

## Intro

<p align="justify">
SNPiR-Python is a Python implementation of the original SNPiR code. SNPiR identifies Genomic Variants (SNPs) in RNA-seq data with high accuracy using several hard filtering methods. The rationale behind reimplementing SNPiR into python is due to speed and modification. 
</p>

## Outline
- [Intro](#Intro)
- [Speed](#Speed)
- [Modifications](#Modifications)
- [Proof](#Proof)
- [References](#References)

## Speed
<p align="justify">
To help speed up the analysis, PBLAT is used in substitution of BLAT. PBLAT is a parallelized method of BLAT, allowing it to run on multiple cpu threads. Additionally SNPiR’s filter_mismatch_first6bp.pl step was parallelized, using multiple threads to increase speed. 
</p>

## Modifications
<p align="justify">
The original SNPiR method utilizes GATK3’s UnifiedGenotyper to identify variants in RNA-seq data. UnifiedGenotyper is now deprecated in favor of the updated GATK4 HaplotypeCaller method for variant identification. Currently SNPiR-Python does not run HaplotypeCaller, but instead takes a VCF file as input, allowing the user freedom to run their own HaplotypeCaller with the GATK best practice or SNPiR recommended parameters. 
The original SNPiR was written in Perl while this reimplementation is written in Python. Perl is becoming less popular as each day passes, giving way to the more widely used Python language. It is subjective whether python is truly better than Perl, but it is more advantageous to utilize the more popular and widely used language Python. In conjunction with the Perl to Python translation, readability was also improved.
</p>

<p align="justify">
The following error and modifications were brought forth by VADiR, a tool that integrates SNPiR for variant identification.  The error occurs when removing mismatches that occur in the first 6 base pairs of a read (filter_mismatch_first6bp.pl) and BLAT realignment (BLAT_candidates.pl). During these steps SNPiR mishandles variant’s CIGAR string, resulting in a wrongful base position shift. This is important if hard-clipped reads are being used. A modification was also made in these steps to prevent searching through unnecessary base positions, thus increasing speed. An additional modification was made when filtering intronic candidates near splice junctions, here exons and genes are skipped if a given variant is not contained within them. A third modification was made during the VCF conversion step, variants with a read depth of 0 are removed to prevent division by zero.
</p>




## Proof
<p align="justify">
The following are precision-recall plots of SNPiR and SNPiR-Python variant identification on the gold standard NA12878 dataset from Genome in a Bottle consortium (Zook et al., 2014; Zook et al., 2019). These plots ensure that SNPiR-Python output does not differ from the original SNPiR. 
</p>

<img align="left" src="https://github.com/broadinstitute/SNPiR-Python/wiki/images/Precision_recall_method.pdf" width="400" />

![Plot](https://github.com/broadinstitute/SNPiR-Python/wiki/images/Precision_recall_method.pdf)
[diagnostic visualizations and tables](https://github.com/broadinstitute/infercnv/wiki/Diagnostic-Plots)

## References 

<ul>
Piskol R, Ramaswami G, Li JB. Reliable identification of genomic variants from RNA-seq data. Am J Hum Genet. 2013 Oct 3;93(4):641-51. doi: 10.1016/j.ajhg.2013.08.008. Epub 2013 Sep 26. PMID: 24075185; PMCID: PMC3791257.
</ul>

<ul> 
Wang C, Davila JI, Baheti S, Bhagwate AV, Wang X, Kocher JP, Slager SL, Feldman AL, Novak AJ, Cerhan JR, Thompson EA, Asmann YW. RVboost: RNA-seq variants prioritization using a boosting method. Bioinformatics. 2014 Dec 1;30(23):3414-6. doi: 10.1093/bioinformatics/btu577. Epub 2014 Aug 27. PMID: 25170027; PMCID: PMC4296157.
</ul>

TL/DR: SNPiR-Python is a faster and updated version of the original SNPiR code 