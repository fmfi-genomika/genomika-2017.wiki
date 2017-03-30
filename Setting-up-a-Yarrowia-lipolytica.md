We want to add new organism Yarrowia lipolytica.
This is what you should do if you want to replicate us:
1. Download data from [ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/002/525/GCF_000002525.2_ASM252v1/](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/002/525/GCF_000002525.2_ASM252v1/). We used `GCF_000002525.2_ASM252v1_cds_from_genomic.fna.gz`. Unzip it and you get `GCF_000002525.2_ASM252v1_cds_from_genomic.fna`. That contains all chromosomes.
2. Crate a new directory `yarLip` in your `gbdb/` directory and put there the .fa file. 
3. Prepare genome files: 
```
    cd /gbdb/yarLip
    faToTwoBit GCF_000002525.2_ASM252v1_cds_from_genomic.fna Yarrowia_lipolytica.GCA_000002525.1.dna.chromosome.A.2bit
    hgFakeAgp -minContigGap=1 GCF_000002525.2_ASM252v1_cds_from_genomic.fna Yarrowia_lipolytica.GCA_000002525.1.dna.chromosome.A.agp
    checkAgpAndFa Yarrowia_lipolytica.GCA_000002525.1.dna.chromosome.A.agp Yarrowia_lipolytica.GCA_000002525.1.dna.chromosome.A.2bit > checkagp.out
    twoBitInfo Yarrowia_lipolytica.GCA_000002525.1.dna.chromosome.A.2bit stdout | sort -k2nr > chrom.sizes
    mkdir -p bed/{chromInfo,gc5Base}
    awk '{printf "%s\t%d\t/my/path/gbdb/yarLip/Yarrowia_lipolytica.GCA_000002525.1.dna.chromosome.A.2bit\n", $1, $2}' chrom.sizes > bed/chromInfo/chromInfo.tab
```
4. Make sure, you have properly set up `.hg.conf` in your `~/` directory. Then create new db with `hgsql -e "create database yarLip;" mysql`
5. `hgsql yarLip < /kentsrc/kent/src/hg/lib/grp.sql`
6. Find what is your secure-file-priv in mysql. `hgsql -e 'SHOW VARIABLES LIKE "secure_file_priv";' mysql` and copy `/gbdb/yarLip/bed/chromInfo/chromInfo.tab` there.  Or you can disable secure-file-priv and play with some user priviledges. 
7. `hgLoadSqlTab yarLip chromInfo /kentsrc/kent/src/hg/lib/chromInfo.sql /var/lib/mysql-files/chromInfo.tab`
8. 
```
    hgGcPercent -wigOut -doGaps -file=stdout -win=5 -verbose=0 yarLip1 yarLip1.2bit | wigEncode stdin bed/gc5Base/gc5Base.{wig,wib} 
    hgGoldGapGl yarLip Yarrowia_lipolytica.GCA_000002525.1.dna.chromosome.A.agp 
    mkdir html
    mkdir wib
    ln -s $( readlink -m bed ) wib/

    hgLoadWiggle -pathPrefix=/gbdb/yarLip/wib yarLip gc5Base bed/gc5Base/gc5Base.wig
```
9. Profit?
