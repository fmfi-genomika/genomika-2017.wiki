# Tracks for different strains
As an inspiration, see Genome variants on human genome version hg19 at http://genome-euro.ucsc.edu/

* Align fasta of reference with fasta of different strain
  * e.g. by last alignment tool https://groups.google.com/forum/#!topic/last-align/bNft9oJLOwc
* Create vcf file with differences
  * It is not clear how to make a file with differences, possibly convert to sam, then use samtools 
  * Or write your own converter
  * or use c-sibelia https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4111117/ http://bioinf.spbau.ru/sibelia
* Upload as track https://genome.ucsc.edu/goldenPath/help/vcf.html
* Instead of vcf, possibly use Personal Genome SNP format https://genome.ucsc.edu/FAQ/FAQformat.html#format10


Saccharomyces cerevisiae strain S288c (reference)
* [S.cer strain Sigma1278b](https://www.ncbi.nlm.nih.gov/genome/15?genome_assembly_id=22536)
* [S.cer strain AWRI796](https://www.ncbi.nlm.nih.gov/genome/15?genome_assembly_id=22537)
* an many others https://www.ncbi.nlm.nih.gov/genome/genomes/15

Yarrowia lipolytica strain CLIB122 (reference)
* [Y.lip. strain PO1f](https://www.ncbi.nlm.nih.gov/genome/194?genome_assembly_id=201942) published: [paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4081999/)
* [Y.lip. strain W29/CLIB89](https://www.ncbi.nlm.nih.gov/genome/194?genome_assembly_id=285090) published: [paper](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0162363)


# Self-alignments / self-chain / segmental duplications
* See self-chain in human genome at http://genome-euro.ucsc.edu/
* Notes how it was created: 
  * https://raw.githubusercontent.com/ucscGenomeBrowser/kent/master/src/hg/makeDb/doc/hg18.txt (section  BLASTZ SELF)
  * https://github.com/ucscGenomeBrowser/kent/blob/master/src/hg/makeDb/doc/hg38/hg38.txt

# Studying evolution in multiple alignments
* [SiPhy](http://portals.broadinstitute.org/genome_bio/siphy/)
* [Accelerated regions](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.0020168#s4)
* [Phast](http://compgen.cshl.edu/phast/)
* [GERP](http://mendel.stanford.edu/SidowLab/downloads/gerp/)

# Chains from protein alignments
* [Chain format](https://genome.ucsc.edu/goldenpath/help/chain.html)
* [More about chains and nets](http://genomewiki.ucsc.edu/index.php/Chains_Nets)
* Export proteins from genepred files (from ensmebl track)
* Align proteins, e.g. by program last (output in maf format, convert to psl by maf-convert), kepp only strong matches, convert from protein coordinates to genomic coordinates
* Create chains, perhaps as in [howto](http://genomewiki.ucsc.edu/index.php/Whole_genome_alignment_howto#Example.2C_step_2:_Chaining)

