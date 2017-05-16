## RepeatMasker Download and Installation
There is whole [quide](http://www.repeatmasker.org/RMDownload.html), which includes registration on [giri](http://www.girinst.org/) (it can take 1-2 days to review your registration).

One additional thing (if you don't have it already) is to install perl packege: `libtext-soundex-perl`.

## Usage
Run this code in your terminal.
```
cd /directory/where/your/fasta/is
RepeatMasker -xsmall my-file.fasta -species "fungi"
```
It will create several output files in the same directory. The most important will be called `my-file.fasta.masked`. It will include masked sequence(s) with lowercase letters. If you want repeats masked by letter `N`, omit `xsmall` option.

## Outputs
Files:
* `/data/yarlip1/repeatMasker/yarLib1.fa.[masked,out]`
* `/data/sacCer3/repeatMasker/sacCer3.fa.[masked,out]`

## Loading to browser

I looked how they do it in [UCSC](https://github.com/ucscGenomeBrowser/kent/blob/master/src/hg/makeDb/doc/hg4.txt). They used `hgLoadOut`, which is dedicated only for outputs from RepeatMasker.

So, the only thing you have to do, is run RepeatMasker, and load the `.out` file as `hgLoadOut sacCer3 sacCer3.fa.out`. It will automatically create track in browser, without running anything else. The track will contain all information from `.out` file.

## [Old] Creating and uploading track
I find out that outputs from RepeatMasker can be loaded without creating some special format, as described in paragraph above.

* short perl script to convert output file `.out` to BED format (basically delete and reorder columns)
* run `hgLoadBed sacCer3 repeat_local sacCer.bed`
* write track info to `kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra`:

```
track repeat_local
shortLabel RepeatMasker (Local)
longLabel Repeating Elements by RepeatMasker  (Local)
group varRep
visibility pack
type bed 6
colorByStrand 255,0,0 0,0,255
```
* run `make alpha` from directory `/kentsrc/kent/src/hg/makeDb/trackDb`
* track is visible in the browser!

