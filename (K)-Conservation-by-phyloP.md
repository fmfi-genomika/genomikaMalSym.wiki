# Prerequisities
* [Phast](http://compgen.cshl.edu/phast/) is already installed on Genomika server, so there's no need to install it.
* From [(J)](https://github.com/fmfi-genomika/genomikaMalSym/wiki/(J)-Multiple-whole-genome-alignment), we know our tree looks like this:
```
((malRes1 malGlo1) ((((malSym1 (malDer1 malCap1)) malEqu1) malNana1) malPac1))
```

# phyloFit and phyloP
* Run (```aln.maf``` is alignment from [(J)](https://github.com/fmfi-genomika/genomikaMalSym/wiki/(J)-Multiple-whole-genome-alignment)):
```
phyloFit --tree "((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))" --msa-format MAF aln.maf
```
* Our .maf file contains characters phyloP does not recognise, so we need to replace them. To do this, run python script located [here](https://github.com/fmfi-genomika/genomikaMalGlo/blob/master/replace_bad_chars.py):
```
python3 remove_bad_chars.py -i aln.maf -o <output_maf_file>
```
* Run phyloP:
```
phyloP --msa-format MAF phyloFit.mod aln.maf > report.txt
```
* Now we need to split our ```.maf``` file.
```
mafSplit -byTarget -useFullSequenceName ignore.bed mafs/ aln.maf
```
# Creating track
* We need to run scripts located [here](https://github.com/fmfi-genomika/genomika-2017/tree/master/phast_scripts). Check the code and adjust it to your needs (e.g. directories).
* Then run them:
```
sh doPhyloFit.sh "((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))"
```
```
sh doPhyloP.sh
```
```
ls wigs/* -format -1 | xargs cat | wigEncode stdin phyloP7way.wig phyloP7way.wib > wigEncode.log 2>&1
```
# Loading to browser
* Add to database:
```
hgLoadWiggle malSym1 phyloP7way_local phyloP7way.wig -pathPrefix=/data/malSym/<your_directory>/
```
* Create trackDb record in ```kentsrc/trackDb/malSym/malSym1/trackDb.ra```:
```
track phyloP7way_local
shortLabel Multiz7way Cons. (local)
longLabel Multiz7way Conservation by PhyloP (local)
group compGeno
visibility full
noInherit on
configurable on
type wig -14.08 6.42
maxHeightPixels 100:50:11
viewLimits -4:4
autoScale off
spanList 1
windowingFunction mean
color 40,40,120
altColor 120,40,40
```
* And update genome browser, by running ```make alpha``` in ```/kentsrc/trackDb/```.