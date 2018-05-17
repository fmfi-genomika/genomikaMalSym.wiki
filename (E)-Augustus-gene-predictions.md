**Goal:** Run gene finder Augustus to create a track with predicted genes for comparison with annotations from different databases.

1. Download and install software from http://bioinf.uni-greifswald.de/augustus/ (Already installed on compbio cluster) -- I have used augustus 3.2.3 since that was the version installed on compbio.
2. Run augustus (takes around 10 minutes):
```
augustus --uniqueGeneId=true \
         --species=ustilago_maydis \
         --progress malSym1.fa > augustus.gtf
``` 
I have used ustilago_maydis model (fungi) since there's no MalSym model. Quote from Augustus docs:
```
Note that for closely related species usually only one version is necessary.
For example, the human version is good for all mammals.
```
3. Postprocess GTF file. 
Note that the last column of GTF file has invalid format for `feature=gene` and `feature=transcript`. We can simply remove these lines since gtfToGenePred can infer the starts and ends of genes from `feature=start_codon` and `feature=stop_codon`. We can also remove comments.
```
cat augustus.gtf | \
grep -v "^#" | \
grep -Pv "\t(gene|transcript)\t" > augustus2.gtf
``` 
4. Convert GTF to GenePredExt:
```
gtfToGenePred -genePredExt augustus2.gtf augustus.genePredExt
```
5. Load data from GenePredExt file to augustus SQL table:
```
hgLoadGenePred -genePredExt malSym1 augustus augustus.genePredExt
```
6. No need to modify `/kentsrc/trackDb/malSym/malSym1/trackDb.ra` since augustus track is already defined in `/kentsrc/trackDb/trackDb.ra`. You just need to name the SQL table as `augustus` -- 2nd positional argument of `hgLoadGenePred`.
7. Update genome browser:
```
cd /kentsrc/trackDb
make alpha
```
# Track Description

If you want to have a separate augustus track description for every organism in the genome browser I recommend to copy the augustus track configuration from `trackDb.ra` to `organism/trackDb.ra` and then create a separate HTML file with a description for the given organism.
See this tutorial how to add the track description [here](https://github.com/fmfi-genomika/genomikaMalSym/wiki/Project-structure-hints-(further-project-changes)).
In this case, I copied the track configuration to `/kentsrc/trackDb/malSym/malSym1/trackDb.ra` and created HTML description in `/kentsrc/trackDb/malSym/malSym1/augustus.html`.

# Useful Links

* [GTF specs](https://www.ensembl.org/info/website/upload/gff.html)
* [GenePredExt](https://genome.ucsc.edu/FAQ/FAQformat#format9)
* [Augustus docs](http://bioinf.uni-greifswald.de/augustus/)
* [Issue #3](https://github.com/fmfi-genomika/genomikaMalSym/issues/3)