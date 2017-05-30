## We prepare sequences for subsequent comparison and alignment using lastdb.

    lastdb -p sacCer proteins_sacCer3.fa

## It create many files: 
    -ls
    proteins_sacCer3.fa  sacCer.bck  sacCer.prj  sacCer.ssp  sacCer.tis  sgdOther.sql
    proteins_yarLip1.fa  sacCer.des  sacCer.sds  sacCer.suf  sacCer3_gene_positions.txt

## Now create alignment between  sacCer and yarlip: 
    lastal -p BL62 sacCer proteins_yarLip1.fa > haf.maf

About strong matches, we don’ t know, what score is consider for strong, find out so score is in interval 87 to 7847 

So, we decided to use score greater than 200. Filter them by script _select_maf_alignments.py_ on our maf file with boundary 200 

    python3 select_maf_alignments.py haf.maf 200 > alignments_200.maf

## And then we need convert it to psl format:
    maf-convert psl -p alignments_200.maf > pls.psl


### Next step is download information about both genomes, involves proteins positions and lengths of chomosones:
    hgsql sacCer3 -B -e "SELECT chrom, size FROM chromInfo" > sacCer_chrom_lengths.txt
    hgsql yarLip1 -B -e "SELECT chrom, size FROM chromInfo" > yarLip_chrom_lengths.txt
    hgsql sacCer3 -B -e "SELECT * FROM ensGene" > sacCer3_gene_positions.txt
    hgsql yarLip1 -B -e "SELECT * FROM ensGenesLocal" > yarLip1_gene_positions.txt


In file _pls.psl_ we have protein alignment yarLip and Saccer. For creating a new track we need convert protein coordinates to genomic coordinates. For this purpose we create script _protein_psl_to_genome_psl.py_ , that use our psl file and files we created in previous step.

    python3 protein_psl_to_genome_psl.py sacCer3_gene_positions.txt yarLip1_gene_positions.txt sacCer_chrom_lengths.txt yarLip_chrom_lengths.txt  pls.psl > chains.psl

Where sacCer was target genome and yarLip was query genome. The result from this script we can simple load to our browser as a new track. More about load tracks is here 
_https://github.com/bbrejova/genomika-2017/wiki/Basics-of-creating-tracks_
Or just use this command: 

    hgLoadPsl sacCer3 -table=proteinChains -tNameIx -clientLoad chains.psl
