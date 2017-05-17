# Links
* [SiPhy](http://portals.broadinstitute.org/genome_bio/siphy/)
* [Accelerated regions](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.0020168#s4)
* [Phast](http://compgen.cshl.edu/phast/)

# Phast
* downloaded `deb` package from [Phast](http://compgen.cshl.edu/phast/)
* installed by `dpkg -i phast.v1_4.x86_64.deb`
* need to run [phyloFit](http://compgen.cshl.edu/phast/help-pages/phyloFit.txt) and [phyloP](http://compgen.cshl.edu/phast/help-pages/phyloP.txt)
  * tree for phyloFit: `((((((sacCer3,sacPar),sacMik),sacKud),sacBay),sacCas),sacKlu)`
```
phyloFit --tree "((((((sacCer3,sacPar),sacMik),sacKud),sacBay),sacCas),sacKlu)" --msa-format MAF multiz7way/maf/chrI.maf
phyloP --msa-format MAF phyloFit.mod multiz7way/maf/chrI.maf > report.txt
```

## Creating track
History:
```
ln -s /gbdb/sacCer3/multiz7way/maf .
./doPhyloFit.sh "((((((sacCer3,sacPar),sacMik),sacKud),sacBay),sacCas),sacKlu)"
./doPhyloP.sh
ls wigs/* -format -1 | xargs cat | wigEncode stdin phyloP7way.wig phyloP7way.wib > wigEncode.log 2>&1 &
hgLoadWiggle sacCer3 phyloP7way_local phyloP7way.wig -pathPrefix=/data/sacCer3/phyloP7wayTrack
```

Added few line to `sacCer/sacCer3/trackDb.ra`:
```
track phyloPalign_local
shortLabel Multiz7way Cons. (local)
longLabel Multiz7way Conservation by PhyloP (local)
group compGeno
visibility full
noInherit on
configurable on
type wig -14.08 6.42
maxHeightPixels 100:50:11
viewLimits -4:4
autoScale off
spanList 1
windowingFunction mean
color 40,40,120
altColor 120,40,40
```
And run `make alpha`.

## Creating track from new alignments

```
ln -s /data/sacCer3/similarOrganisms/alligned_data2/new-aln-parts maf
./doPhyloFit.sh "(sacCer3, (sacPar, (sacMik, (sacKud, (sacArb, (sacEub, sacUva))))))"
./doPhyloP.sh
ls wigs/* -format -1 | xargs cat | wigEncode stdin phyloPalign.wig phyloPalign.wib > wigEncode.log 2>&1 &
hgLoadWiggle sacCer3 phyloPalign_local phyloPalign.wig -pathPrefix=/data/sacCer3/phyloPalignTrack
```
Last line output:
```
...
WARNING: Exceeded chrXVI size 1033845 > 948066. dropping 85780 data point(s)
...
```

Change `trackDb.ra` in similar way as with the old alignments, only use new name `phyloPalign_local` and run `make alpha`.

```
track phyloPalign_local
shortLabel Align Cons. (local)
longLabel New Alignment Conservation by PhyloP (local)
group compGeno
visibility full
noInherit on
configurable on
type wig -14.08 6.42
maxHeightPixels 100:50:11
viewLimits -4:4
autoScale off
spanList 1
windowingFunction mean
color 40,40,120
altColor 120,40,40
```