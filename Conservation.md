# Display conservation 
How to from this page:
[http://genomewiki.ucsc.edu/index.php/Whole_genome_alignment_howto](http://genomewiki.ucsc.edu/index.php/Whole_genome_alignment_howto)

I installed PhastCons:
https://github.com/CshlSiepelLab/phast

At first it is necessary to compute a model in a `/data/sacCer3/similarOrganisms/alligned_data2`:

`~/phast/bin/phyloFit -t "(sacCer3, (sacPar, (sacMik, (sacKud, (sacArb, (sacEub, sacUva))))))" -i MAF maf/32649.maf`

Then I run script:

```
 mkdir mostCons
 mkdir wig
 for i in maf/*.maf; do \
         x=`basename $i .maf`;
         phastCons --target-coverage 0.25 --expected-length 12 \
          --rho 0.4 --msa-format MAF $i phyloFit.mod \
          --seqname `cat $i | head -n 3  | tail -n 1 | tr -s ' ' | cut -f 2 -d ' ' | cut -d. -f2` \
          --most-conserved mostCons/$x.bed > wig/$x.wig; \
 done
```

Then these commands display the track:

```
cat wig/*.wig > sacCer3.pp
wigEncode sacCer3.pp sacCer3.wig sacCer3.wib
mkdir /gbdb/sacCer3/sacCerAlignConsLocal
sudo cp sacCer3.wib /gbdb/sacCer3/sacCerAlignConsLocal
hgLoadWiggle  -pathPrefix=/gbdb/sacCer3/sacCerAlignConsLocal sacCer3 sacCerAlignConsLocal sacCer3.wig
```

Track looks like this:

```
track sacCerAlignConsLocal
shortLabel cons new
longLabel Conservation new
group compGeno
visibility full
noInherit on
configurable on
type wig -5 5
maxHeightPixels 100:50:11
viewLimits -1:2
autoScale off
spanList 1
windowingFunction mean
color 40,40,120
altColor 120,40,40
```
