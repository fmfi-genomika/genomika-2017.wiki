This page explains how to add protein coding gene track to DB step by step. We followed steps given on the wiki page [How to add track to DB and display it on page](https://github.com/bbrejova/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page). 

## **Saccharomyces cerevisiae genome ([sacCer](http://fungi.ensembl.org/Saccharomyces_cerevisiae/Info/Index))**
### Adding track to DB
* Download [gff3 file](ftp://ftp.ensemblgenomes.org/pub/fungi/release-34/gff3/saccharomyces_cerevisiae/Saccharomyces_cerevisiae.R64-1-1.34.gff3.gz).
* Convert gff3 file to bed file with script (here will be link to script once it is available). Name of my file in bed format is sacCer.bed
`perl convert_gff3_to_bed.pl Saccharomyces_cerevisiae.R64-1-1.34.gff3 sacCer.bed`
* Create folder for track for example `/data/sacCer3/geneTrackEnsemble` and put your file in bed format there.
* Copy track to db with: `hgLoadBed sacCer3 ensGenesSacCer sacCer.bed`

### Update and show
* Write your track info into: `/kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra`
* Gene track for sacCer:

`track ensGenesSacCer

shortLabel Genes from Ensemble

longLabel Protein-Coding Genes from Ensemble

group genes

visibility full

type bed 8

color 255,0,0
`
* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/sacCer/` and `make alpha`

## **Yarrowia lipolytica genome ([yarLip](http://fungi.ensembl.org/Yarrowia_lipolytica/Info/Index))**
### Adding track to DB
* Download [gff3 file](ftp://ftp.ensemblgenomes.org/pub/fungi/release-34/gff3/yarrowia_lipolytica/Yarrowia_lipolytica.GCA_000002525.1.34.gff3.gz).
* Convert gff3 file to bed file with script (here will be link to script once it is available). Name of my file in bed format is yarLip.bed

`perl convert_gff3_to_bed.pl Yarrowia_lipolytica.GCA_000002525.1.34.gff3 yarLip.bed`
* Create folder for track for example `/data/yarLip1/geneTrackEnsemble` and put your file in bed format there.
* Copy track to db with: `hgLoadBed yarLip1 ensGenesYarLip yarLip.bed`

### Update and show
* Write your track info into: `/kentsrc/kent/src/hg/makeDb/trackDb/yarLip/yarLip1/trackDb.ra` (For now there are no read permisions)
* Gene track for yarLip:

`track ensGenesYarLip

shortLabel Genes from Ensemble

longLabel Protein-Coding Genes from Ensemble

group genes

visibility full

type bed 8

color 255,0,0
`
* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/yarLip/` and `make alpha`
