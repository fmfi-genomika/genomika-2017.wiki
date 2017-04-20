## We prepare sequences for subsequent comparison and alignment using lastal.

lastdb -p sacCer proteins_sacCer3.fa 

## It create many files: 
    -ls
    proteins_sacCer3.fa  sacCer.bck  sacCer.prj  sacCer.ssp  sacCer.tis  sgdOther.sql
    proteins_yarLip1.fa  sacCer.des  sacCer.sds  sacCer.suf  sacCer3_gene_positions.txt

Now create alignment between  sacCer and yarlip: 

    lastal -p BL62 sacCer proteins_yarLip1.fa > haf.maf

We need convert this to psl format:

    maf-convert psl haf.maf > pls.psl

About strong matches, we don’ t know, what score is consider for strong, find out so score is in interval 87 to 7847 

    sed  's/score=//' haf.maf |grep "^a.*"| cut -d" " -f2 |sort -n > pom
    sed ':a;N;$!ba;s/\n/ /g' pom > sorted
