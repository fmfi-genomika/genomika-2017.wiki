_I still have some bugs in showing track, hope someone would be able to help :)._

## Adding track to DB
* Create separate directory for track in `/data/sacCer3/` (whole text is about adding CG percent track to saccer).
* create/copy track file to directory
* copy track to db with: `hgLoad* database tableName file`, there is different hgLoad* script for each file type, for example I had .wig file, so I used script `hgLoadWiggle`, my command:

`hgLoadWiggle sacCer3 gc5Base_local gc5Base.wig -pathPrefix=/data/sacCer3/gc5BaseTrack`,

 it is **crucial** to give path to binary file or disable binary files (see hgLoad* script options) 

## Update and show
Now we have to tell browser to display our track :).
* Open file `/kentsrc/kent/src/hg/makeDb/trackDb/trackDb.ra` to see how tracks look like.
* Write your track into: `/kentsrc/kent/src/hg/makeDb/trackDb/sacCer/sacCer3/trackDb.ra` . My track:

```
track gc5Base_local 
shortLabel GC Percent Local
longLabel GC Percent in 5-Base Windows Local
group map
visibility full
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
type wig 0 100
html gc5BaseLocal
```

* go back to directory `/kentsrc/kent/src/hg/makeDb/trackDb/` and run `make alpha`
* now open browser and it should be working... But...

## Missing fileName column
* I had an error in browser with missing fileName column in my table. I tried to add column and fill it with text _file.txt_. Well, it does not work as you can see: http://genomika.compbio.fmph.uniba.sk/cgi-bin/hgTracks?db=sacCer3&lastVirtModeType=default&lastVirtModeExtraState=&virtModeType=default&virtMode=0&nonVirtPosition=&position=chrIV%3A767836-777835&hgsid=73_5sEJnJyfnBd4ug1dyLblCMuLaf6N

## Adding description
If you want your track to have custom html description, you can do it with our custom script (not sure if there is a better way to do it). First create your desired html. Example html is at `trackDescriptions/decsription.txt`, please follow it's style. 

Then run `python3 loadDescription.py <database> <password> <track> <html_file>` at `trackDescriptions` directory. It should work.

#### Footnote

Any suggestions? :)

**Solution:**

I had an incorrect type of data (bigWig), it should have been `type wig 0 100`.



