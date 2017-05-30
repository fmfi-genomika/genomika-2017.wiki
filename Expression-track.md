Mapped reads are usually in .bam (Binary sequence Alignment/Map) format, but, although the UCSC Genome Browser supports .bam format, kentools cannot load this format to internal database, therefore we need to convert files to supported wiggle (.wig) format.

First, we have to sort .bam file by coordinates using `samtools`:

`samtools sort <input>.bam -o <input>.sorted.bam`

Next, we have to create an index file for bam (.bai file):

`samtools index <input>.sorted.bam`

Now we can create a pileup - file, that for every base contains coverage and some other information. We will redirect output through pipe to a perl command, that will create raw .wig file:

`samtools mpileup <input>.sorted.bam | perl -ne 'BEGIN{print "track type=wiggle_0 name=<input> description=<input>\n"};($c, $start, undef, $depth) = split; if ($c ne $lastC) { print "variableStep chrom=$c\n"; };$lastC=$c;next unless $. % 10 ==0;print "$start\t$depth\n" unless $depth<3;' > <input>.raw.wig`

Final step in data processing is to convert raw .wig file to processed .wig file and to create .wib file:

`cat <input>.raw.wig | wigEncode stdin <input>.wig <input>.wib`

Rest of adding .wig file to Genome Browser is described here:
Rest of the process is decribed [here](https://github.com/bbrejova/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page).