# Basic installation of running browser

Installing genome browse is described as 
> trying to solve a Rubik's cube in a knife fight

by [unofficial tutorial](http://www.oliverelliott.org/article/bioinformatics/tut_genomebrowser/). 

Please, do not be afraid. In fact, it can only take you two lines of code. 

    wget https://raw.githubusercontent.com/maximilianh/browserInstall/master/browserSetup.sh
    bash installBrowser.sh

Refer to [E-notações](https://enotacoes.wordpress.com/2009/09/03/installing-a-minimal-ucsc-mirror-in-ubuntu-jaunty-64-bits/)  (I know that the name is scary)

# Further installation (Kent tools, mirror of sacCer3, part of uniprot)

    # Copy compiled kent tools to /usr/local/bin
    cp ~macko44/bin/x86_64/* /usr/local/bin
    chmod g+ws /usr/local/apache/cgi-bin/

    ln -s /kentsrc/kent/src/product/installer/browserSetup.sh .
    # change "ONLY_GENOMES=0" inside the script
    # (disable downloading large generic databases)
    sudo bash browserSetup.sh mirror sacCer3

    # switch to off-line mode
    sudo bash browserSetup.sh -f

    # copy .hg.conf to home directory (no group/other priviledges)
    hgsql sacCer3
    drop table xenoRefGene;
    # this table requires more data and makes it difficult to work with browser

    # make the following changes to /kentsrc/kent/src/hg/makeDb/trackDb/makefile
    # DBS = sacCer3 # no other databases needed
    # BUILD_TRIX = /bin/true # disable call back to UCSC

    # now reload the track definitions
    cd /kentsrc/kent/src/hg/makeDb/trackDb
    make alpha

    # download portions of uniProt database so that we have at least
    # partial pages for proteins
    hgsql mysql
    create database uniProt;

    wget ftp://hgdownload.cse.ucsc.edu/mysql/uniProt/displayId.frm
    wget ftp://hgdownload.cse.ucsc.edu/mysql/uniProt/displayId.MYD
    wget ftp://hgdownload.cse.ucsc.edu/mysql/uniProt/displayId.MYI
    # stop mysql server
    /etc/init.d/mysql stop
    # move to the right place
    chown mysql.mysql displayId.*
    mv displayId.* /var/lib/mysql/uniProt
    # start mysql server again
    /etc/init.d/mysql start