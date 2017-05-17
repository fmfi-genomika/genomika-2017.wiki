# Self alignments for [sacCer](http://genomika.compbio.fmph.uniba.sk/cgi-bin/hgTracks?db=sacCer3&lastVirtModeType=default&lastVirtModeExtraState=&virtModeType=default&virtMode=0&nonVirtPosition=&position=chrIV%3A765966-775965&hgsid=194_HMz92NSPIOktaV9OnaXjBY10rH8t)

## File preparation for self chains
* Create working directory for self chains 
* mkdir ~/blastzSelf
* In this directory create config file DEF and put following text.
```
SEQ1_DIR=~/blastzSelf/sacCer3/selfNib/sacCer3.2bit
SEQ1_LEN=~/blastzSelf/sacCer3/self.sizes
SEQ1_CHUNK=10000000
SEQ1_LAP=10000
SEQ2_DIR=~/blastzSelf/sacCer3/selfNib/sacCer3.2bit
SEQ2_LEN=~/blastzSelf/sacCer3/self.sizes
SEQ2_CHUNK=10000000
SEQ2_LAP=0

BASE=~/blastzSelf
BLASTZ=~/lastz-distrib-1.04.00/src/lastz --notrivial
export PATH=/usr/bin:/bin:/usr/local/bin
```

* Create sacCer3.2bit and self.sizes file from sacCer3.fa

```
faToTwoBit sacCer3.fa sacCer3.2bit
twoBitInfo sacCer3.2bit stdout | sort -k2rn > self.sizes
```

* Create directory `~blastzSelf/sacCer3/selfNib` and put sacCer3.2bit file there
* Put file self.sizes into directory `~blastzSelf/sacCer3/`

* Copy directory `/kentsrc/kent/src/hg/utils/automation/` into working directory

* Replace file `automation/doBlastzChainNet.pl` with file [doBlastzChainNet.pl](https://github.com/bbrejova/genomika-2017/blob/master/selfChains/doBlastzChainNet.pl)

* Add files [HgLocaleScript.pm](https://github.com/bbrejova/genomika-2017/blob/master/selfChains/HgLocaleScript.pm) and [dropSelf.pl](https://github.com/bbrejova/genomika-2017/blob/master/selfChains/dropSelf.pl) to your working directory

## Run script

```
time perl automation/doBlastzChainNet.pl -verbose=2 -chainMinScore=10000 -chainLinearGap=medium `pwd`/DEF > blastz.out 2>&1 &
```

* Chain was loaded into database.

## Update and show

* Write track info into `kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra`
```
track chainSelf
type chain sacCer3
otherDb sacCer3
shortLabel Self Chains (Local)
longLabel Self Chains (Local)
group compGeno
visibility pack
color 0,0,0
altColor 100,50,0
matrix 16 91,-114,-31,-123,-114,100,-125,-31,-31,-125,100,-114,-123,-31,-114,91
matrixHeader A,C,G,T
chainMinScore 10000
chainLinearGap medium
html chainNet
```

* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/` and `make alpha`


# Self alignments for [yarLip](http://genomika.compbio.fmph.uniba.sk/cgi-bin/hgTracks?db=yarLip1&lastVirtModeType=default&lastVirtModeExtraState=&virtModeType=default&virtMode=0&nonVirtPosition=&position=chrD%3A1500-3000&hgsid=194_HMz92NSPIOktaV9OnaXjBY10rH8t)

## File preparation for self chains
* Create working directory for self chains 
* mkdir ~/blastzSelfYarLip
* In this directory create config file DEF and put following text.
```
SEQ1_DIR=~/blastzSelfYarLip/yarLip1/selfNib/yarLip1.2bit
SEQ1_LEN=~/blastzSelfYarLip/yarLip1/self.sizes
SEQ1_CHUNK=10000000
SEQ1_LAP=10000
SEQ2_DIR=~/blastzSelfYarLip/yarLip1/selfNib/yarLip1.2bit
SEQ2_LEN=~/blastzSelfYarLip/yarLip1/self.sizes
SEQ2_CHUNK=10000000
SEQ2_LAP=0

BASE=~/blastzSelfYarLip
BLASTZ=~/lastz-distrib-1.04.00/src/lastz --notrivial
export PATH=/usr/bin:/bin:/usr/local/bin
```

* Create yarLip1.2bit and self.sizes file from yarLip1.fa

```
faToTwoBit yarLip1.fa yarLip1.2bit
twoBitInfo yarLip1.2bit stdout | sort -k2rn > self.sizes
```

* Create directory `~blastzSelfYarLip/yarLip1/selfNib` and put yarLip1.2bit file there
* Put file self.sizes into directory `~blastzSelfYarLip/yarLip1/`

* Copy directory `/kentsrc/kent/src/hg/utils/automation/` into working directory

* Replace file `automation/doBlastzChainNet.pl` with file [doBlastzChainNet.pl](https://github.com/bbrejova/genomika-2017/blob/master/selfChains/doBlastzChainNet.pl)

* Add files [HgLocaleScript.pm](https://github.com/bbrejova/genomika-2017/blob/master/selfChains/HgLocaleScript.pm) and [dropSelf.pl](https://github.com/bbrejova/genomika-2017/blob/master/selfChains/dropSelf.pl) to your working directory

## Run script

```
time perl automation/doBlastzChainNet.pl -verbose=2 -chainMinScore=10000 -chainLinearGap=medium `pwd`/DEF > blastz.out 2>&1 &
```

* Chain was loaded into database.

## Update and show

* Write track info into `kentsrc/kent/src/hg/makeDb/trackDb/yarLip/yarLip1/trackDb.ra`
```
track chainSelf
type chain yarLip1
otherDb yarLip1
shortLabel Self Chains (Local)
longLabel Self Chains (Local)
group compGeno
visibility pack
color 0,0,0
altColor 100,50,0
matrix 16 91,-114,-31,-123,-114,100,-125,-31,-31,-125,100,-114,-123,-31,-114,91
matrixHeader A,C,G,T
chainMinScore 10000
chainLinearGap medium
html chainNet
```

* Go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/` and `make alpha`

