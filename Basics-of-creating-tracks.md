Here are basic facts needed for working on the server and creating new tracks

# Getting Access to MySQL

Copy file /data/.hg.conf to your home directory! (this will allow database access)
Set rights:

    cp /data/.hg.conf ~
    chmod og-rw ~/.hg.conf

Access sacCer3 database:

    hgsql sacCer3

# Basic documentation

The following files on the server contain some basic documentation:
* Adding new tracks [/kentsrc/kent/src/hg/doc/addTrack.txt](https://github.com/ucscGenomeBrowser/kent/blob/master/src/hg/doc/addTrack.txt)
* Documentation on how tracks for sacCer3 were built [/kentsrc/kent/src/hg/makeDb/doc/sacCer3.txt](https://github.com/ucscGenomeBrowser/kent/blob/master/src/hg/makeDb/doc/sacCer3.txt)
  * We can use similar tools/commands to build our tracks
* [File formats used in the browser](https://genome.ucsc.edu/FAQ/FAQformat)

# Where to put file on the server

Any files downloaded, important intermediate files, final version of files later stored in database: 
* /data/sacCer3
* /data/yarLip1
(create directories for individual tracks)

Final files used in the browser, which are not stored in the database (genome sequences, alignments, etc.):
* /gbdb/sacCer3

Make all files readable and writable for www-data
