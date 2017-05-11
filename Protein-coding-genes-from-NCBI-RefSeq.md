This page explains how to add protein coding gene track from NCBI RefSeq to DB step by step. We followed steps given on the wiki page [How to add track to DB and display it on page](https://github.com/bbrejova/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page) and [Protein coding genes from EnsembleFungi](https://github.com/bbrejova/genomika-2017/wiki/Protein-coding-genes-from-EnsembleFungi) with little modifications.

## **Saccharomyces cerevisiae genome ([sacCer](https://www.ncbi.nlm.nih.gov/assembly/GCF_000146045.2))**
### Adding track to DB
* Download [gff file](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/146/045/GCF_000146045.2_R64/GCF_000146045.2_R64_genomic.gff.gz).
* Edit chromosome names in the gff file first column with script [preparegff3.py](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/preparegff3.py), in my case `python3 preparegff3.py refseq_GCF_000146045.2_R64_genomic.gff` Output file will have `_chromosomes` appended to original name (e.g. refseq_GCF_000146045.2_R64_genomic_chromosomes.gff).
* Convert gff file to gtf file with script [gff3togtf.pl](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/gff3togtf.pl). Name of my file in gtf format is saccer.gtf
`perl gff3togtf.pl refseq_GCF_000146045.2_R64_genomic_chromosomes.gff > saccer.gtf 2> saccer.gtf.err`
* Create folder for track for example `/data/sacCer3/geneTrackRefSeq` and put your file in gtf format and files which were created by script there.
* Correct gene names with command: `cat saccer.gtf | sed -e "s/CDS://" > saccer.roman.gtf`
* Process gene names (after gene name correction) in gtf file with script [processgtf.py](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/processgtf.py) Inputs are original gff gene annotation file and corrected gtf file, in my case `python3 processgtf.py refseq_GCF_000146045.2_R64_genomic.gff saccer.roman.gtf`. Output file will have `.ensembl` appended to original name (e.g. saccer.roman.ensembl.gtf).
* Copy track to db with: `ldHgGene -gtf sacCer3 geneTrackRefSeq_local saccer.roman.ensembl.gtf`
* Correct otherFeatures names with command: `cat otherFeatures.bed | sed -re "s/(transcript:)([-a-zA-Z0-9\(\)]+)(\t[0-9\.]\t[-\+\.]\t[-a-zA-Z0-9\(\)]+,\smRNA)/\2_mRNA\3/" > otherFeatures.roman.bed`
* Process names (after feature name correction) in otherFeatures file with script [processothers.py](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/processothers.py) Inputs are original gff gene annotation file and otherFeatures bed file, in my case `python3 processothers.py refseq_GCF_000146045.2_R64_genomic.gff otherFeatures.bed`. Output file will have `.ensembl` appended to original name (e.g. otherFeatures.ensembl.bed).

* Create sql file `othersTrackRefSeq_local.sql`:

```
CREATE TABLE othersTrackRefSeq_local (
    bin smallint not null,	# Index field
    chrom varchar(255) not null,	# Chromosome in chrNN format
    chromStart int not null,	# Start (zero based)
    chromEnd int not null,	# End (non-inclusive)
    name varchar(255) not null,	# Feature name
    score int not null,	# Always 0
    strand char(1) not null,	# Strand: +, - or .
    type varchar(255) not null,	# Feature type
              #Indices
    INDEX(chrom(8),bin),
    INDEX(name(12))
);
```

* Copy track to DB with: `hgLoadBed -allowStartEqualEnd sacCer3 othersTrackRefSeq_local otherFeatures.roman.ensembl.bed -tab -sqlTable=othersTrackRefSeq_local.sql`

### Update and show
* Write your track info into: `/kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra`
* Gene track for sacCer:

```
track geneTrackRefSeq_local
shortLabel Genes from RefSeq (local)
longLabel Protein-Coding Genes from RefSeq (local)
group genes
priority 39
visibility pack
color 0,0,255
type genePred
hgGene on
hgsid on
directUrl /cgi-bin/hgGene?hgg_gene=%s&hgg_chrom=%s&hgg_start=%d&hgg_end=%d&hgg_type=%s&db=%s
exonArrows on
```
* Other features track for sacCer:
```
track othersTrackRefSeq_local
shortLabel RefSeq Other (local)
longLabel Other Features from NCBI RefSeq
group genes
priority 39.1
visibility pack
color 26,175,0
type bed 6 +
exonArrows on
```

* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/` and `make alpha`

## **Yarrowia lipolytica genome ([yarLip](https://www.ncbi.nlm.nih.gov/assembly/GCF_000002525.2))**
### Adding track to DB
* Download [gff file](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/002/525/GCF_000002525.2_ASM252v1/GCF_000002525.2_ASM252v1_genomic.gff.gz).
* Edit chromosome names in the gff file first column with script [preparegff3.py](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/preparegff3.py), in my case `python3 preparegff3.py refseq_GCF_000002525.2_ASM252v1_genomic.gff` Output file will have `_chromosomes` appended to original name (e.g. refseq_GCF_000002525.2_ASM252v1_genomic_chromosomes.gff).
* Convert gff file to gtf file with script [gff3togtf.pl](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/gff3togtf.pl). Name of my file in gtf format is yarlip.gtf
`perl gff3togtf.pl refseq_GCF_000002525.2_ASM252v1_genomic_chromosomes.gff > yarlip.gtf 2> yarlip.gtf.err`
* Create folder for track for example `/data/yarLip1/geneTrackRefSeq` and put your file in gtf format and files which were created by script there.
* Correct gene names with command: `cat yarlip.gtf | sed -e "s/CDS://" > yarlip.roman.gtf`
* Process gene names (after gene name correction) in gtf file with script [processgtf.py](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/processgtf.py) Inputs are original gff gene annotation file and corrected gtf file, in my case `python3 processgtf.py refseq_GCF_000002525.2_ASM252v1_genomic.gff yarlip.roman.gtf`. Output file will have `.ensembl` appended to original name (e.g. yarlip.roman.ensembl.gtf).
* Copy track to db with: `ldHgGene -gtf yarLip1 geneTrackRefSeq_local yarlip.roman.ensembl.gtf`
* Correct otherFeatures names with command: `cat otherFeatures.bed | sed -re "s/(transcript:)([-a-zA-Z0-9\(\)]+)(\t[0-9\.]\t[-\+\.]\t[-a-zA-Z0-9\(\)]+,\smRNA)/\2_mRNA\3/" > otherFeatures.roman.bed`
* Process names (after feature name correction) in otherFeatures file with script [processothers.py](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/processothers.py) Inputs are original gff gene annotation file and otherFeatures bed file, in my case `python3 processothers.py refseq_GCF_000002525.2_ASM252v1_genomic.gff otherFeatures.bed`. Output file will have `.ensembl` appended to original name (e.g. otherFeatures.ensembl.bed).

* Create sql file `othersTrackRefSeq_local.sql`:

```
CREATE TABLE othersTrackRefSeq_local (
    bin smallint not null,	# Index field
    chrom varchar(255) not null,	# Chromosome in chrNN format
    chromStart int not null,	# Start (zero based)
    chromEnd int not null,	# End (non-inclusive)
    name varchar(255) not null,	# Feature name
    score int not null,	# Always 0
    strand char(1) not null,	# Strand: +, - or .
    type varchar(255) not null,	# Feature type
              #Indices
    INDEX(chrom(8),bin),
    INDEX(name(12))
);
```

* Copy track to DB with: `hgLoadBed -allowStartEqualEnd yarLip1 othersTrackRefSeq_local otherFeatures.roman.ensembl.bed -tab -sqlTable=othersTrackRefSeq_local.sql`

### Update and show
* Write your track info into: `/kentsrc/kent/src/hg/makeDb/trackDb/yarLip/yarLip1/trackDb.ra` (For now there are no read permisions)
* Gene track for yarLip:

```
track genesTrackRefSeq_local
shortLabel Genes from RefSeq (local)
longLabel Protein-Coding Genes from RefSeq (local)
group genes
priority 39
visibility pack
color 0,0,255
type genePred
hgGene on
hgsid on
exonArrows on
```

* Other features track for yarLip:
```
track othersTrackRefSeq_local
shortLabel RefSeq Other (local)
longLabel Other Features from NCBI RefSeq
group genes
priority 39.1
visibility pack
color 26,175,0
type bed 6 +
exonArrows on
```
* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/` and `make alpha`
