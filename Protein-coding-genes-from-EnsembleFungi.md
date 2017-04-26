This page explains how to add protein coding gene track to DB step by step. We followed steps given on the wiki page [How to add track to DB and display it on page](https://github.com/bbrejova/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page). 

## **Saccharomyces cerevisiae genome ([sacCer](http://fungi.ensembl.org/Saccharomyces_cerevisiae/Info/Index))**
### Adding track to DB
* Download [gff3 file](ftp://ftp.ensemblgenomes.org/pub/fungi/release-34/gff3/saccharomyces_cerevisiae/Saccharomyces_cerevisiae.R64-1-1.34.gff3.gz).
* Convert gff3 file to gtf file with script [ggf3togtf.pl](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/gff3togtf.pl). Name of my file in gtf format is sacCer.gtf
`perl gff3togtf.pl Saccharomyces_cerevisiae.R64-1-1.34.gff3 > sacCer.gtf 2> sacCer.gtf.stderr`
* Create folder for track for example `/data/sacCer3/geneTrackEnsemble` and put your file in gtf format and files which were created by script there.
* Correct gene names with command: `cat sacCer.gtf | sed -e "s/CDS://" > sacCer3.roman.gtf`
* Copy track to db with: `ldHgGene -gtf sacCer3 ensGenesLocal sacCer3.roman.gtf`
* Correct otherFeatures names with command: `cat otherFeatures.bed | sed -re "s/(transcript:)([-a-zA-Z0-9\(\)]+)(\t[0-9\.]\t[-\+\.]\t[-a-zA-Z0-9\(\)]+,\smRNA)/\2_mRNA\3/" > otherFeatures.roman.bed`
* Create sql:

```
CREATE TABLE ensOtherLocal (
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

* Copy track to DB with: `hgLoadBed -allowStartEqualEnd sacCer3 ensOtherLocal otherFeatures.roman.bed -tab -sqlTable=ensOtherLocal.sql`

### Update and show
* Write your track info into: `/kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra`
* Gene track for sacCer:

```
track ensGenesLocal
shortLabel Ensemble Genes (Local)
longLabel Protein-Coding Genes from Ensemble Genome Database (Local)
group genes
priority 39
visibility pack
color 255,0,0
type genePred
hgGene on
hgsid on
directUrl /cgi-bin/hgGene?hgg_gene=%s&hgg_chrom=%s&hgg_start=%d&hgg_end=%d&hgg_type=%s&db=%s
exonArrows on
```
* Other features track for sacCer:
```
track ensOtherLocal
shortLabel Ensemble Other (Local)
longLabel Other Features from Ensemble Genome Database (Local)
group genes
priority 39.1
visibility pack
color 0,0,255
type bed 6 +
exonArrows on
```

* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/` and `make alpha`

## **Yarrowia lipolytica genome ([yarLip](http://fungi.ensembl.org/Yarrowia_lipolytica/Info/Index))**
### Adding track to DB
* Download [gff3 file](ftp://ftp.ensemblgenomes.org/pub/fungi/release-34/gff3/yarrowia_lipolytica/Yarrowia_lipolytica.GCA_000002525.1.34.gff3.gz).
* Convert gff3 file to gtf file with script ([gff3togtf.pl](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/gff3togtf.pl)). Name of my file in gtf format is yarLip.gtf

`perl gff3togtf.pl Yarrowia_lipolytica.GCA_000002525.1.34.gff3 > yarLip.gtf 2> yarLip.gtf.stderr`
* Create folder for track for example `/data/yarLip1/geneTrackEnsemble` and put your file in gtf format and other files created by script there.
* Correct gene names with command: `cat yarLip.gtf | sed -e "s/CDS://" > yarLip1.roman.gtf`
* Copy track to db with: `ldHgGene -gtf yarLip1 ensGenesLocal yarLip1.roman.gtf`
* Correct otherFeatures names with command: `cat otherFeatures.bed | sed -re "s/(transcript:)([-a-zA-Z0-9\(\)]+)(\t[0-9\.]\t[-\+\.]\t[-a-zA-Z0-9\(\)]+,\smRNA)/\2_mRNA\3/" > otherFeatures.roman.bed`
* Create sql:
```
CREATE TABLE ensOtherLocal (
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

* Copy track to DB with: `hgLoadBed -allowStartEqualEnd yarLip1 ensOtherLocal otherFeatures.roman.bed -tab -sqlTable=ensOtherLocal.sql`

### Update and show
* Write your track info into: `/kentsrc/kent/src/hg/makeDb/trackDb/yarLip/yarLip1/trackDb.ra` (For now there are no read permisions)
* Gene track for yarLip:

```
track ensGenesLocal
shortLabel Ensemble Genes (Local)
longLabel Protein-Coding Genes from Ensemble Genome Database (Local)
group genes
priority 39
visibility pack
color 255,0,0
type genePred
hgGene on
hgsid on
exonArrows on
```

* Other features track for yarLip:
```
track ensOtherLocal
shortLabel Ensemble Other (Local)
longLabel Other Features from Ensemble Genome Database (Local)
group genes
priority 39.1
visibility pack
color 0,0,255
type bed 6 +
exonArrows on
```
* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/` and `make alpha`
