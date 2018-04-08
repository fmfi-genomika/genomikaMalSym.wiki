Inspired by steps from https://github.com/fmfi-genomika/genomika-2017/wiki/Protein-coding-genes-from-EnsembleFungi

* Download [gff3 file](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/900/149/145/GCA_900149145.1_Msy_ATCC_42132_Feb2016/GCA_900149145.1_Msy_ATCC_42132_Feb2016_genomic.gff.gz) and rename to desired name.
* Convert gff3 file to gtf file with script [gff3togtf.pl](https://github.com/bbrejova/genomika-2017/blob/master/track_scripts/gff3togtf.pl).
`perl gff3togtf.pl filename.gff3 > filename.gtf 2> filename.gtf.stderr`
* After running `gff3togtf.pl` file, 'chr' prefix is appended to chromosomes names in `otherFeatures.bed` and
  `output.gtf` file which might not be desired. This can be changed by commenting out the code in `gff3togtf.pl` file (search for lines that prints 'chr')
  or using [remove_chr_prefix.py](https://github.com/fmfi-genomika/genomika-2017/blob/master/track_scripts/remove_chr_prefix.py)
  ```
   python3 remove_chr_prefix.py malSym.gtf > output.gtf.tmp
   python3 remove_chr_prefix.py otherFeatures.bed > otherFeatures.bed.tmp
   rm output.gtf && rm otherFeatures.bed && mv output.gtf.tmp output.gtf && mv otherFeatures.bed.tmp otherFeatures.bed
  ``` 
* Create folder for track for example `/data/malSym/geneTrackEnsemble` and put your file in gtf format and files which were created by script there.
* Correct gene names with command: `cat filename.gtf | sed -e "s/CDS://" > filename.roman.gtf`
* Copy track to db with: `ldHgGene -gtf filename ensGenesLocal filename.roman.gtf`
* Correct otherFeatures names with command: `cat otherFeatures.bed | sed -re "s/(transcript:)([-a-zA-Z0-9\(\)]+)(\t[0-9\.]\t[-\+\.]\t[-a-zA-Z0-9\(\)]+,\smRNA)/\2_mRNA\3/" > otherFeatures.roman.bed`
* Create `ensOtherLocal.sql` file:
```
CREATE TABLE ensOtherLocal (
    bin smallint not null,	# Index field
    chrom varchar(255) not null,	# Chromosome in chrNN format
    chromStart int not null,	# Start (zero based)
    chromEnd int not null,	# End (non-inclusive)
    name varchar(255) not null,	# Feature name
    score int not null,	# Always 0
    strand char(1) not null,	# Strand: +, - or .
    type varchar(255) not null,	# Feature type
              #Indices
    INDEX(chrom(8),bin),
    INDEX(name(12))
);
```
* Copy track to DB with: `hgLoadBed -allowStartEqualEnd malSym1 ensOtherLocal otherFeatures.roman.bed -tab -sqlTable=ensOtherLocal.sql`

### Additional steps
Inspired by https://github.com/fmfi-genomika/genomikaMalGlo/wiki/Protein-coding-genes-from-NCBI-RefSeq-(malGlo)
#### Use appropriate IDs for naming genes:
* Check how many distinct pairs of `transript_id`s and `PROTEIN_ID`s are in `malSym.gtf`:
```
cat malSym.gtf |sed -e 's#^.*transcript_id\s"##g' | sed -e 's#";.*\sPROTEIN_ID "# #' | sed -e 's#";.*$##' | uniq | wc -l
```
`4484`
* Check how many distinct `PROTEIN_ID`s are in `malSym.gtf`:
```
cat malSym.gtf |sed -e 's#^.*transcript_id\s"##g' | sed -e 's#";.*\sPROTEIN_ID "# #' | sed -e 's#";.*$##' | uniq | awk '{print $2}' | uniq | wc -l
```
`4484`
The same number suggests that `PROTEIN_ID` is unique per each `transcript_id`.

#### mRNA items in other item track are redundant, should be omitted and also items covering entire chromosome (type=region):
Run `removeTrashlines.py` located in `/data/malSym/geneTrackEnsemble/`.
```
python3 removeTrashlines.py < otherFeatures.roman.bed > otherFeaturesFiltered.roman.bed
```
And load it in DB:
```
hgLoadBed -allowStartEqualEnd malSym1 ensOtherLocal otherFeaturesFiltered.roman.bed -tab -sqlTable=ensOtherLocal.sql
```

### Update and show
* Write your track info into: `/kentsrc/trackDb/malSym/malSym1/trackDb.ra`
```
track ensGenesLocal
shortLabel Ensemble Genes
longLabel Protein-Coding Genes from Ensemble Genome Database
group genes
priority 39
visibility pack
color 255,0,0
type genePred
hgGene on
hgsid on
exonArrows on
baseColorUseCds given
baseColorDefault genomicCodons
```
* Other features track for malSym:
```
track ensOtherLocal
shortLabel Ensemble Other
longLabel Other Features from Ensemble Genome Database
group genes
priority 39.1
visibility pack
color 0,0,255
type bed 6 +
exonArrows on
```
* Go back to directory `/kentsrc/trackDb/` and `make alpha`
* There must be newline in `/kentsrc/trackDb/trackDb.ra` between each track group otherwise the `make alpha` fails
  with error similar to this
  ```
  make[1]: *** [malSym1_alpha] Error 255
  make[1]: Leaving directory '/kentsrc/trackDb'
  makefile:67: recipe for target 'alpha' failed
  make: *** [alpha] Error 2