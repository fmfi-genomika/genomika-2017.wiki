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

## Creating and uploading track

* short perl script to convert output file `.out` to BED format (basically delete and reorder columns)
* run `hgLoadBed sacCer3 repeat_local sacCer.bed`
* write track info to `kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra`:

```
track repeat_local
shortLabel Repeats
longLabel Repeats from repeat Masker
group varRep
visibility full
type bed 6
colorByStrand 255,0,0 0,0,255
```
* run `make alpha` from directory `/kentsrc/kent/src/hg/makeDb/trackDb`
* track is visible in the browser!

