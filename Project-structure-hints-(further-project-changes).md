### Where are .js files stored?

See `/kentsrc/kent/src/hg/js`.

### How to compile changes in .js files?
  Save the file (also if nothing was changed, in case that the corresponding file in apache folder was modified directly).

Run `make top` and then `make alpha`.

### How to compile changes in .c files?
  Change directory to `/kentsrc/kent/src/` and run `make alpha`.


  Then change directory to `/kentsrc/kent/src/hg` and run `make alpha`.

###  From which directory are files served to client?
  See `/usr/local/apache/`.

  Javascript files are served from `/usr/local/apache/htdocs/js`.

###  What is the main/root file of the application?
The `/kentsrc/kent/src/lib/htmshell.c` file is responsible for rendering the skeleton of the application.

### Where do I find the docs?
There is bunch of README files across the directories.

### How do I add description to each track?
Create .html file in `/kentsrc/trackDb/myGenome/.../` directory e.g. `myTrack.html`.

Add `myTrack.html` file to `/kentsrc/trackDb/myGenome/.../trackDb.ra` file as shown below (without .html extension):
```
track myTrack

...

html myTrack
``` 

Run `make alpha` from `/kentsrc/trackDb/` directory.

Some tracks already contains .html files in the `/kentsrc/trackDb/` directory and may be reusued. The the .html
file does not override current content, but is appened to it. Rather than changing this file, create a copy as it might be shared by multiple genomes.

### How do I add description for a genome?
Create `description.html` file in the `/gbdb/yourGenome/html` folder. The `yourGenome` might
be `malSym1` or whatever alias you use for the genome.

To add custom image accessible from `description.html` file add it to `/usr/local/apache/htdocs/images/` folder.
Image can be easily download directly from command line using `curl url > myImage.png`.

###  Search specific pattern in folders?
  This might help `grep -rnw '/path/to/somewhere/' -e 'pattern'`.

### Fix search error (WIP, few notes)
* the browser looks for `/gbdb/malSym1/transMap/V4/malSym1.ensembl.transMapV4.bigPsl` file which does not exist even for sacCer3, but if query gene is not found also sasCer3 searches for that file and error is displayed
* `.bigPsl` is a table format commonly used to store alignments
* in documentation (https://genome.ucsc.edu/goldenPath/help/bigPsl.html) one should create `.bigPsl` file along with `fetchChromSizes` command which seems to be unavailble
* the `/kentsrc/kent/src/hg/hgTracks/hgTracks.c` file takes care of search form submissions (more than 9000 lines)
* there seems to be no breaking changes it sacCer `/gbdb` or `/data` folders, nor in database specific to genes tracks
