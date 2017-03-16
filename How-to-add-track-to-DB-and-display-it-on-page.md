_I still have some bugs in showing track, hope someone would be able to help :)._

## Adding track to DB
* Create separate directory for track in `/data/sacCer3/` (whole text is about adding CG percent track to saccer).
* create/copy track file to directory
* copy track to db with: `hgLoad* database tableName file`, there is different hgLoad* scripts for each file type, for example I had .wig file, so I used script `hgLoadWiggle`, my command:
`hgLoadWiggle sacCer3 gc5Base_local gc5Base.wig -pathPrefix=/data/sacCer3/gc5BaseTrack`, it is crucial to give path to binary file or disable binary files (see hgLoad* script options) 

## Update and show
Now we have to tell browser to display our track :).
* Open file /kentsrc/kent/src/hg/makeDb/trackDb/trackDb.ra to see how tracks look like.
* Write your track into: /kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra . My track:
`track gc5Base_local
shortLabel GC Percent
longLabel GC Percent in 5-Base Windows
group map
visibility full/pack/hide
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
type bigWig 0 100
html gc5Base`
* go back to directory /kentsrc/kent/src/hg/makeDb/trackDb/ and run `make alpha`



