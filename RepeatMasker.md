## RepeatMasker Download and Installation
There is whole [quide](http://www.repeatmasker.org/RMDownload.html), which includes registration on [giri](http://www.girinst.org/) (it can take 1-2 days to review your registration).

One additional thing (if you don't have it already) is to install perl packege: `libtext-soundex-perl`.

## Usage
Run this code in your terminal.
```
cd /directory/where/your/fasta/is
RepeatMasker -xsmall my-file.fasta
```
It will create several output files in the same directory. The most important will be called `my-file.fasta.masked`. It will include masked sequence(s) with lowercase letters. If you want repeats masked by letter `N`, omit `xsmall` option.