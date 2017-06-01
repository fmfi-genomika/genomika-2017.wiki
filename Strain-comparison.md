# Tracks for different strains

We have our reference genome assembly and an assembly of different strain we would like to compare (both in FASTA format). Edit chromosomal names in second strain FASTA if necessary!

We will use [c-sibelia](http://bioinf.spbau.ru/sibelia) to create a Variant Call Format file (.vcf) that contains variations between reference and our second assembly sequence:

`c-sibelia <reference>.fa <assembly>.fa`

Now we have to process our produced VCF file so UCSC can display it correctly.

First, we have to compress VCF. That will leave us with `.vcf.gz` file:

`bgzip <name>.vcf`

As a second step, we will create an index file for our compressed vcf.gz:

`tabix -p vcf <name>.vcf.gz`

Now we have to move our vcf.gz and our vcf.gz.tbi files to a place that is accessible via http, https or ftp (preferably somewhere on the localhost).

Open your `trackDb.ra` file (for example `/kentsrc/kent/src/hg/makeDb/trackDb/yarLip/yarLip1/trackDb.ra`) and append these track configurations (with changes where necessary):

```
track yarLip1-clib89
bigDataUrl http://davinci.fmph.uniba.sk/~krampl3/yarLip1-clib89.vcf.gz
shortLabel CLIB89 variants (L)
longLabel Variants between Y. lipolytica strain CLIB122 and strain CLIB89 (L)
type vcfTabix
visibility pack
group varRep
```
Change your working directory to `/kentsrc/kent/src/hg/makeDb/trackDb` and `make alpha`.

Now .vcf file should be available as track on Genome Browser.

Strains used in comparisons:

Saccharomyces cerevisiae strain S288c (reference)
* [S.cer strain Sigma1278b](https://www.ncbi.nlm.nih.gov/genome/15?genome_assembly_id=22536)
* [S.cer strain AWRI796](https://www.ncbi.nlm.nih.gov/genome/15?genome_assembly_id=22537)

Yarrowia lipolytica strain CLIB122 (reference)
* [Y.lip. strain PO1f](https://www.ncbi.nlm.nih.gov/genome/194?genome_assembly_id=201942) published: [paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4081999/)
* [Y.lip. strain W29/CLIB89](https://www.ncbi.nlm.nih.gov/genome/194?genome_assembly_id=285090) published: [paper](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0162363)

