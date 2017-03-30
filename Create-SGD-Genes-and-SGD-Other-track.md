Easy way to create SGD/SGD Other tracks using folowed commands apply on file S.cerevisiae.gff

    kensrc/kent/src/hg/makeDb/outside/yeast/hgSgdGff3/sgdGffToGtf.pl S.cerevisiae.gff > sacCer3.sgdGene.gtf 2> sacCer3.gtf.stderr

    cat sacCer3.sgdGene.gtf | sed -e "s/_CDS//" > sacCer3.sgdGene.roman.gtf

    hgsql -N -e "select name from sgdGene;" sacCer3 | sort -u > name.sgdGene.txt

    hgLoadBed -allowStartEqualEnd sacCer3 sgdOther otherFeatures.bed -tab -sqlTable=kensrc/kent/src/hg/lib/sgdOther.sql  