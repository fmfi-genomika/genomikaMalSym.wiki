Use steps from https://github.com/fmfi-genomika/genomika-2017/wiki/Protein-coding-genes-from-EnsembleFungi

## Additional tips/suggestions ##
### Using `gff3togtf.pl` file ###

* after running `perl gff3togtf.pl input.gff > output.gtf 2> output.gtf.stderr11`
  the `gff3togtf.pl` file appends 'chr' prefix to chromosomes names in `otherFeatures.bed` and
  `output.gtf` file which might not be desired
* this can be changed by commenting out the code in `gff3togtf.pl` file (search for lines that prints 'chr')
  or using the commands below
  ```
   python3 remove_chr_prefix.py malSym.gtf > output.gtf.tmp
   python3 remove_chr_prefix.py otherFeatures.bed > otherFeatures.bed.tmp
   rm output.gtf && rm otherFeatures.bed && mv output.gtf.tmp output.gtf && mv otherFeatures.bed.tmp otherFeatures.bed
  ``` 
* files `gff3togtf.pl` and `remove_chr_prefix.py` are located inside `track_scripts` folder inside `genomika-2017` repository

### Editing `trackDb.ra` ###
* There must be newline between each track group otherwise the `make alpha` fails
  with error similar to this
  ```
  make[1]: *** [malSym1_alpha] Error 255
  make[1]: Leaving directory '/kentsrc/trackDb'
  makefile:67: recipe for target 'alpha' failed
  make: *** [alpha] Error 2
  ```
* line `directUrl /cgi-bin/hgGene?hgg_gene=%s&hgg_chrom=%s&hgg_start=%d&hgg_end=%d&hgg_type=%s&db=%s`
  should be removed or commented out with #, otherwise you see sql error when clicking
  on gene in the genome browser application similar to this
  ```
  Can't start query: select count(*) from knownGene where name = 'cds3' mySQL error 1146: Table 
  'malSym1.knownGene' doesn't exist (profile=<noProfile>, host=localhost, db=malSym1)
  ```
