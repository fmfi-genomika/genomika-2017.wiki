**Task:**

Create track with fixed shortmatch - GGGTTAGTCA

**Process:**

1. We created Python script to process fasta file, script finds matches on both strands (we also generated antisense track from fasta) and process them to **bed** file, script is here: 
https://github.com/bbrejova/genomika-2017/blob/master/telomericRepeats/findRepeats.py
2. load track to db:
`hgLoadBed yarLip1 telomeric_repeat_local telomeric.bed`
3. track data in trackDb.ra:
``` 
track telomeric_repeat_local
shortLabel Telomeric Repeats
longLabel Telomeric Repeats
group map
visibility full
type bed 6
colorByStrand 255,0,0 0,0,255
```



