This document summarize our git workflow and code management.
PLEASE READ IT!

### Branches
We will use [git-flow](http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/) or at least it's principles.
Brief description: There are two main branches: develop (development state) and master (production state). Each thing you do should be done in a new branch (Name is just some short description of feature. Do not use spaces, use dashes(-)). After you are done, merge this branch to master (if you want, add someone as reviewer). 
Develop branch will be merged to master from time to time by someone brave and responsible. 

### Clones/ Forks
I do not think we need to use forks. If you want, you are free to do so.
Clone this repository in you home directory on `genomika.compbio.fmph.uniba.sk` server.
You can set up ssh keys and credentials there. All your code can be developed there (or on your own computer). 

There will be a special clone of this repository at `/genomikasrc`. 

### Feature branches
If you want, you can use fit flow naming convention. If you write your new script for counting GC content, name it `GC-content` or `fuature__GC-content`.

If you modify some script from `kent/src`, please make first commit with unmodified version of this script to keep track on all changes that were made. Then do as you please. 
After you are done with your branch, make a bull request (on github page for example). 



