# SNPiR-Python

## Intro

<p align="justify">
SNPiR was implemented with several updates and modifications to improve on execution efficiency. Our reimplementation details are detailed below.
</p>

## Outline
- [Intro](#Intro)
- [Original SNPiR Overview](#Original-SNPiR-Overview)
- [Modifications](#Modifications)
- [Proof](#Proof)
- [References](#References)

## Original SNPiR Overview
<p align="justify">
There are eight major steps performed during SNPiR’s variant identification. The first step is to identify variants using GATK3 UnifiedGenotyper. UnifiedGenotyper takes an aligned bam file and outputs the variants as a VCF file. The second step takes the VCF output from the first step and converts it into a dataframe. After conversion, variants with a quality score (Q) less than 20 are filtered as these are considered low quality.The third step removes variants if the position of the variant is within the first 6 base-pairs of a read. The fourth step uses Bedtools subtract to remove variants that are found in repetitive reads as defined by RepeatMasker annotations provided by UCSC Genome Browser. In the fifth step, the distance to the nearest splice junction is calculated for each variant. Variants that have a distance within 4 base-pairs are removed. The sixth step removes variants if there is a homopolymer run that is greater than or equal to 5 base-pairs. The seventh step verifies that variant supporting reads are uniquely mapped to the genome using BLAT. Each read’s best hit is required to overlap the variant site. Additionally, the second best hit must have a score < 95% of the best hit. If a read does not meet these requirements, it is removed. The eighth step uses Bedtools to remove RNA-editing variants that have been identified through high-throughput studies. 
</p>

## Modifications

### VADiR Influence

<p align="justify">
The original SNPiR paper was published in 2013. Following SNPiR’s publication, the variant identification method VADiR that integrates 3 different variant callers, which includes SNPiR, was published in 2018. VADiR proposed several modifications to the original SNPiR code. These modifications are described below. 
</p>

<p align="justify">
VADiR identified an error on the third and seventh steps of SNPiR. During these steps the CIGAR-string of variants with hard-clipped reads are mishandled, resulting in a wrongful base position shift. This is important if hard-clipped reads are being used. VADiR corrected this by not changing read positon when an “H” is encountered in the CIGAR-letters. An additional modification was made in the third and seventh steps that prevents searching through unnecessary base positions that come after the variant position of interest, thus limiting the number of iterations and increasing speed. Another modification is proposed in the fifth step while filtering intronic candidates near splice junctions, genes and exons are skipped if a given variant is not contained within them, again limiting iterations and improving speed. A third modification was made in step one during VCF conversion, variants with a read depth of 0 are removed to prevent division by zero errors.
</p>

### SNPiR-Python 

<p align="justify">
SNPiR-Python is a revised version of the original SNPiR code that incorporates VADiR’s proposed modifications along with additional modifications to improve efficiency. The following are the additionally proposed changes applied to SNPiR-Python.

In the seventh step, BLAT is used for remapping reads that contain variants to ensure that these reads are uniquely mapped to the genome. To improve the speed of this process, BLAT was replaced with PBLAT. PBLAT is a parallelized method of BLAT, allowing it to run on multiple cpu threads. In the third step, the process in which variants found within the first 6 base pairs of reads are filtered out has been parallelized, allowing the use of multiple cpu threads to reduce processing time. 
The original SNPiR method utilizes GATK3 UnifiedGenotyper to identify variants in RNA-seq data. UnifiedGenotyper is now deprecated in favor of the updated GATK4 HaplotypeCaller method for variant identification. SNPiR and SNPiR-Python can both take UnifiedGenotyper and HaplotypeCaller VCFs as inputs. For the CTAT-Mutations pipeline analysis, GATK4 HaplotypeCaller was used with SNPiR-Python. 

</p>


## Proof
<p align="justify">
The following is a precision-recall plot of SNPiR and our reimplementation (SNPiR-Python) variant identification on the gold standard NA12878 dataset from Genome in a Bottle consortium (Zook et al., 2014; Zook et al., 2019). This analysis was performed leveraging GATK3 UnifiedGenotyper and benchmarking variant predictions
</p>

<img src="https://github.com/broadinstitute/SNPiR-Python/wiki/images/SNPiR_Precision_recall_method.png" />



## References 

<ul>
- Piskol R, Ramaswami G, Li JB. Reliable identification of genomic variants from RNA-seq data. Am J Hum Genet. 2013 Oct 3;93(4):641-51. doi: 10.1016/j.ajhg.2013.08.008. Epub 2013 Sep 26. PMID: 24075185; PMCID: PMC3791257.
</ul>

<ul> 
- Wang C, Davila JI, Baheti S, Bhagwate AV, Wang X, Kocher JP, Slager SL, Feldman AL, Novak AJ, Cerhan JR, Thompson EA, Asmann YW. RVboost: RNA-seq variants prioritization using a boosting method. Bioinformatics. 2014 Dec 1;30(23):3414-6. doi: 10.1093/bioinformatics/btu577. Epub 2014 Aug 27. PMID: 25170027; PMCID: PMC4296157.
</ul>

TL/DR: SNPiR-Python is a faster and updated version of the original SNPiR code 