### Rational
We want to keep track of things that we did / changed Compared to the original repository. This is a bit tricky, because we are in fact working on a single directory.

### Branches
If you do something that could take more than one commit, please create a branch. Otherwise push directly to master.
If you are not sure, create a branch.

### Clones / Forks
I do not think we need to use forks. If you want, you are free to do so.
Clone this repository in you home directory on `genomika.compbio.fmph.uniba.sk` server.
You can set up ssh keys and credentials there. All your code can be developed there (or on your own computer).

### How to modify something
If you create new file, just add it to the repository as it is.

If you modify some file that already existed in genome browser (`kent/src`), please make first commit with unmodified version of this script to keep track on all changes that were made. Then do as you please.

If you modify some file, that must sit on a specific location in the codebase ( `/ kentsrc / kent / src / hg / makedb / trackDb / trackDb.ra`), modify it in that location, but in your git as well (just to log the change). Please add an entry to file `Modified.txt` with relativ path to the file in repository and with absolut path to the real possition of file in genome browser (like `/ kentsrc / kent / src / hg / makedb / trackDb / trackDb.ra`).

This is suboptimal, but should work fine for us. Other suggestions are welcomed. Please note that we can not (do not want to) fork the original genome browser, because that thing has like 300MB.