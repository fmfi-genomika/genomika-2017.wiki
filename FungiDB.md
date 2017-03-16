Current Release: http://fungidb.org/common/downloads/Current_Release/

Yarrowia lipolytica gff: http://fungidb.org/common/downloads/Current_Release/YlipolyticaCLIB122/gff/data/
Saccharomyces cerevisiae gff: http://fungidb.org/common/downloads/Current_Release/ScerevisiaeS288c/gff/data/

Browser: http://fungidb.org/cgi-bin/gbrowse/fungidb

[**Synteny**](http://fungidb.org/fungidb/app/record/gene/YHR169W#SyntenyGbrowseUrl)

Example of a gene: http://fungidb.org/fungidb/app/record/gene/YIL009C-A

## Tracks

* Gene Models
  * Introns
    * RNASeq Unified Splice Site Junctions (filtered)
    * RNASeq Unified Splice Site Junctions (inclusive)
  * Transcripts
    * Annotated Transcripts (with UTRs in gray when available)
    * Gene Density
    * Gene Density (in Overview)
    * Gene Density (in Region)
* Orthology and synteny
  * Syntenic Sequences and Genes (Shaded by Orthology)
* Genetic variation
  * A. fumigatus Af293
    * Aligned SNPs (Paired-End)
      * Multiple A. fumigatus Strains
        * Aligned Genomic Sequence Reads
          * A1163 Coverage aligned to afumAf293 [Reads < 3k; Bases < 100bp]
    * Aligned genome sequence reads
      * Multiple A. fumigatus Strains
  * DNA polymorphism
    * SNPs by coding potential
* Transcriptomics
* Sequence analysis
  * BLAT and Blast Alingments
    * EST Alignments
    * NRDB BLAT Alignments
    * Popset Isolate Sequence Alignments
  * Coding Potential
    * 3-frame translation (forward; zoom to <400nt for sequence)
    * ORF >= 150 nucleotides (50 amino acids)
    * ORF >= 600 nucleotides (200 amino acids)
    * 3-frame translation (reverse; zoom to <400nt for sequence)
    * ORF >= 300 nucleotides (100 amino acids)
  * Sequence composition, complexity and repeats
    * Low Complexity Regions
    * Sequence/GC content (zoom to <130 nt for sequence)
    * Tandem Repeats
  * Sequence sites, features and motifs  click to open all subtracks
    * DNA binding
      * Restriction Sites
        * Restriction Sites

## How to get to chromosome
* On top right of FungiDB, there is box labeled Gene Text Search.
* You can write there, for example "Saccharomyces cerevisiae".
* It will open a search.
* The second big box is filter, you can filter by organism. So choose section "Saccharomyces", and there "Saccharomyces cerevisiae".
* You will then see only results for this organism.
* In the third box, you can choose between two tabs: Gene Results, Genome view
* If you want to see whole chromosomes, you choose Genome View.
* There, you will see all chromosomes for "Saccharomyces cerevisiae".
* CHoose, for example VIII chromosome. You should be on page http://fungidb.org/fungidb/app/record/genomic-sequence/BK006934
* From section "Sequence analysis", you can get to genome browser.
* In Genome browser, in tab "Select Tracks", choose all tracks you want to see.
* In tab "Browser", cestion "Search", in combobox choose "Download Track Data" and click "Go". It will download gff3 file with selected tracks.


## Data Access Policy
http://fungidb.org/fungidb/showXmlDataContent.do?name=XmlQuestions.About#use

The data at this site is provided freely for public use, through the contributions of many researchers including those involved in generating the genome sequences. The data is not guaranteed to be accurate as it often reflects the results of ongoing research. When using data obtained from FungiDB or an EuPathDB project, it is important to cite the original publications and contributors of that data.

## Pathways Files
There is folder [pathwayFiles](http://fungidb.org/common/downloads/pathwayFiles/) in Downloads -- Data Files, with two subdirectiories: KEGG and MetaCyc. Both of them are full of xgmml files.