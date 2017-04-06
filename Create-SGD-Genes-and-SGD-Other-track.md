Easy way to create SGD/SGD Other tracks using followed commands apply on file S.cerevisiae.gff. There are from file /kentsrc/kent/src/hg/makeDb/doc/sacCer3.txt. The first script only edit url coding, it is in directory 
https://github.com/bbrejova/genomika-2017/tree/master/sgd

* python urldecodegff.py S.cerevisiae.gff > sacCerDecoded.gff

We edit original script from kentsrc/kent/src/hg/makeDb/outside/yeast/hgSgdGff3/sgdGffToGtf.pl
* /data/sacCer3/sgdTrack/sgdGffToGtf.pl sacCerDecoded.gff > sacCer3.sgdGene.gtf 2> sacCer3.gtf.stderr

* cat sacCer3.sgdGene.gtf | sed -e "s/_CDS//" > sacCer3.sgdGene.roman.gtf

* hgsql -N -e "select name from sgdGene;" sacCer3 | sort -u > name.sgdGene.txt

* hgLoadBed -allowStartEqualEnd sacCer3 sgdOther otherFeatures.bed -tab -sqlTable=kensrc/kent/src/hg/lib/sgdOther.sql  