# Multiple alignment of several species in maf format for sacCer

Reference organism:
* sacCer Saccharomyces cerevisiae strain S288c

Tree
* e.g. paper Shen et al 2016 [Reconstructing the Backbone of the Saccharomycotina Yeast Phylogeny Using Genome-Scale Data](http://www.g3journal.org/content/6/12/3927.full) Figure 3 or 7

S.cer. related organisms
* USCS genome browser has sacPar, sacMik, sacKud, sacEuby, sacCas, sacUva
  * Saccharomyces paradoxus
  * Saccharomyces mikatae 
  * Saccharomyces kudriavzevii 
  * Saccharomyces eubayanus
  * Saccharomyces castelli aka Naumovozyma castellii
  * Saccharomyces uvarum

Software: tba package (installed on compbio, several different tools)
* [manual](https://www.bx.psu.edu/miller_lab/dist/tba_howto.pdf)
* tba needs sequence names in a special format >species:chrom:1:+:size Script to do that is at /projects2/schPom-orfs/scripts/preprocFa.pl but you can find a more authoritative one or write your own (e.g. run faSize -detailed to get chromosome sizes, the read fasta line by line and each time you see > change format and add size
* also potentially find out what UCSC is using to make big alignments with many species
* Their HOWTO: http://genomewiki.ucsc.edu/index.php/Whole_genome_alignment_howto

Example of use of tba in a different project:

```
# preproc needs to seek in stream, does not work for pipes
zcat ../orig-genomes/schCry.fa.gz > tmp
../scripts/preprocFa.pl schCry < tmp > schCry
rm tmp
zcat ../orig-genomes/schJap.fa.gz > tmp
../scripts/preprocFa.pl schJap < tmp > schJap
rm tmp
zcat ../orig-genomes/schOct.fa.gz > tmp
../scripts/preprocFa.pl schOct < tmp > schOct
rm tmp


all_bz - F=schPom '((schPom (schOct schCry)) schJap)' >tasklist
# run blastz (from tasklist)
binqsub -N R-po 'blastzWrapper schPom schOct Y=9000 H=0  | lav2maf /dev/stdin schPom schOct | maf_sort /dev/stdin schPom > schPom.schOct.orig.maf'
binqsub -N R-pc 'blastzWrapper schPom schCry Y=9000 H=0  | lav2maf /dev/stdin schPom schCry | maf_sort /dev/stdin schPom > schPom.schCry.orig.maf'
binqsub -N R-pj 'blastzWrapper schPom schJap Y=9000 H=0  | lav2maf /dev/stdin schPom schJap | maf_sort /dev/stdin schPom > schPom.schJap.orig.maf'
binqsub -N R-oc 'blastzWrapper schOct schCry Y=9000 H=0  | lav2maf /dev/stdin schOct schCry | maf_sort /dev/stdin schOct > schOct.schCry.orig.maf'
binqsub -N R-oj 'blastzWrapper schOct schJap Y=9000 H=0  | lav2maf /dev/stdin schOct schJap | maf_sort /dev/stdin schOct > schOct.schJap.orig.maf'
binqsub -N R-cj 'blastzWrapper schCry schJap Y=9000 H=0  | lav2maf /dev/stdin schCry schJap | maf_sort /dev/stdin schCry > schCry.schJap.orig.maf'
# run single coverage (from tasklist)
single_cov2 schPom.schOct.orig.maf R=schPom > schPom.schOct.sing.maf
single_cov2 schPom.schCry.orig.maf R=schPom > schPom.schCry.sing.maf
single_cov2 schPom.schJap.orig.maf R=schPom > schPom.schJap.sing.maf
single_cov2 schOct.schCry.orig.maf  > schOct.schCry.sing.maf
single_cov2 schOct.schJap.orig.maf  > schOct.schJap.sing.maf
single_cov2 schCry.schJap.orig.maf  > schCry.schJap.sing.maf

binqsub -N R-tba 'tba "((schPom (schOct schCry)) schJap)" *.sing.maf tmp.maf'
# create order.list with one species per line
mafOrder tmp.maf order.list tmp2.maf
mafFilter -needComp=schPom -minRow=1 tmp2.maf >tmp3.maf
# rejected needComp: 8715 blocks
mafSplit -byTarget -useHashedName=16 ggg aln-parts/ tmp3.maf
mkdir new-aln-parts
ls aln-parts/* | perl -lane 'system("maf_sort $F[0] schPom >new-$F[0]")'
# beware: arbitrary order of chromosomes: 
cat new-aln-parts/* | grep -v eof > aln.maf
```


Example of use of tba in a our project:

```
# change script to_tba.py to contain correct file names
# BE CAREFULL! REFERENCE ORGANISM MUST HAVE THE SAME NAME AS DATABASE (sacCer3, not sacCer).
python to_tba.py

mv *.fa usrname@server:/folder   # mofe files on some server
rename 's/\.fa$//' *.fa  # strip the .fa

# create tasks
all_bz - F=sacCer3 '(((((sacCer3 sacPar) sacMik) sacKud) sacArb) (sacEub sacUva))' >tasklist

# make them run in paralel
perl -lane 'print "binqsub -N R-$. \"$_\""' tasklist > paralel_tasks
grep "blastzWrapper" paralel_tasks > blast_tasks
grep "single_cov2" paralel_tasks > cov_tasks

# submit blast tasks
bash blast_tasks

# submit cov tasks, when blast tasks are done
bash cov_tasks

binqsub -N R-tba 'tba "(((((sacCer3 sacPar) sacMik) sacKud) sacArb) (sacEub sacUva))" *.sing.maf tmp.maf'
# create order.list with one species per line
mafOrder tmp.maf order.list tmp2.maf
mafFilter -needComp=sacCer3 -minRow=1 tmp2.maf >tmp3.maf
# rejected needComp: 8715 blocks
mafSplit -byTarget -useHashedName=16 ggg aln-parts/ tmp3.maf
mkdir new-aln-parts
ls aln-parts/* | perl -lane 'system("maf_sort $F[0] sacCer3 >new-$F[0]")'
# beware: arbitrary order of chromosomes: 
cat new-aln-parts/* | grep -v eof > aln.maf
```

To show allignmenst on page, run `bash show_alignment.sh`.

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


# Display alignments
Name of the organism in the alignments must be same as database name. So I replaced sacCer with sacCer3:

`Sed -ie ‘s/sacCer/sacCer3/g’ aln.maf`

In the directory `/data/sacCer3/similarOrganisms/alligned_data2` I run these commands to load sacCer to db:

```
cd /data/sacCer3/similarOrganisms/alligned_data
sudo hgLoadMafSummary sacCer3 sacCerMultAlignLocal aln.maf
sudo cp aln.maf /gbdb/sacCer3/sacCerMultAlignLocal/
cd /gbdb/sacCer3/sacCerMultAlignLocal/
sudo hgLoadMaf sacCer3 sacCerMultAlignLocal
cd /kentsrc/kent/src/hg/makeDb/trackDb/
make alpha
```


Before I added this track to `/kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra`:

```
track sacCerMultAlignLocal2
shortLabel saccerAlign
longLabel Saccer Alignment
group compGeno
speciesOrder sacCer3 sacPar sacMik sacKud sacArb sacEub sacUva
visibility full
color 0,0,255
type wigMaf
viewLimits 0:1
autoScale off
maxHeightPixels 50:50:11
```


Track does not work, it is problably caused by wrong chromozome names in maf files. 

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
