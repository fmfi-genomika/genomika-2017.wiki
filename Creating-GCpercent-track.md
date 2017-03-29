Found hg script, which creates GCpercent track:

`hgGcPercent -wigOut -doGaps -win=5 -file=stdout -verbose=0 sacCer3 sacCer3.2bit  | wigEncode stdin gc5Base.wig gc5Base.wib`

* Common data formats for this track are wig and bigWig.
* I run the script in new track folder `/data/sacCer3/gc5BaseTrack`.

Rest of the process is decribed here: https://github.com/bbrejova/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page





