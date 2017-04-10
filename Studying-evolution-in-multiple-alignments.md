# Links
* [SiPhy](http://portals.broadinstitute.org/genome_bio/siphy/)
* [Accelerated regions](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.0020168#s4)
* [Phast](http://compgen.cshl.edu/phast/)

# Phast
* downloaded `deb` package from [Phast](http://compgen.cshl.edu/phast/)
* installed by `dpkg -i phast.v1_4.x86_64.deb`
* need to run [phyloFit](http://compgen.cshl.edu/phast/help-pages/phyloFit.txt) and [phyloP](http://compgen.cshl.edu/phast/help-pages/phyloP.txt)
  * tree for phyloFit: `((((((sacCer3,sacPar),sacMik),sacKud),sacBay),sacCas),sacKlu)`
```
phyloFit --tree "((((((sacCer3,sacPar),sacMik),sacKud),sacBay),sacCas),sacKlu)" --msa-format MAF multiz7way/maf/chrI.maf
phyloP --msa-format MAF phyloFit.mod multiz7way/maf/chrI.maf > report.txt
```