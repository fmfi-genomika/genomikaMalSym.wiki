**Goal**: Get a score for each position which says how much is the position conserved among the other organisms from multiple alignment in task J.

**Input**: Multiple sequence alignment (MSA) from task J -- `aln.maf`

# Create WIB File with Conservation Levels

This is our phylogenetic tree from task J:
```
TREE="((malRes1,malGlo1),((((malSym1,(malDer1,malCap1)),malEqu1),malNana1),malPac1))"
```
Fit phylo-HMM to MSA:
```
phyloFit -t "${TREE}" -i MAF aln.maf
``` 
Split MAF file into chromosomes and run Viterbi algorithm to infer the conservation levels:
```
mkdir chrom_split
mafSplit -byTarget -useFullSequenceName _ chrom_split/ aln.maf
mkdir -p mostConserved
mkdir -p wigs
for i in chrom_split/*.maf; do \
       x=`basename $i .maf`;
       phastCons --target-coverage 0.25 --expected-length 12 \
        --rho 0.4 --msa-format MAF $i phyloFit.mod \
        --seqname $x \
        --most-conserved mostConserved/$x.bed > wigs/$x.wig; \
done
```
Merge *.wig files (text format) and convert them to *.wib (binary format):
```
ORG="malSym1"
cat wigs/*.wig > ${ORG}.pp
wigEncode ${ORG}.pp ${ORG}.wig ${ORG}.wib
```

# Create the Track

Copy the file to gbdb and load it into the database:
```
mkdir -p /gbdb/${ORG}/${ORG}AlignConsLocal
cp ${ORG}.wib /gbdb/${ORG}/${ORG}AlignConsLocal
hgLoadWiggle  -pathPrefix=/gbdb/${ORG}/${ORG}AlignConsLocal \
   ${ORG} ${ORG}AlignConsLocal ${ORG}.wig
```
Add the track to trackDb.ra:
```
track malSym1AlignConsLocal                                                                                                                                                                                                                    
shortLabel Multiz PhastCons                                                                                                                                                                                                                    
longLabel Multiz7way Convervation by PhastCons                                                                                                                                                                                                 
group compGeno                                                                                                                                                                                                                                 
visibility full                                                                                                                                                                                                                                
noInherit on                                                                                                                                                                                                                                   
configurable on                                                                                                                                                                                                                                
type wig -5 5                                                                                                                                                                                                                                  
maxHeightPixels 100:50:11                                                                                                                                                                                                                      
viewLimits -1:2                                                                                                                                                                                                                                
autoScale off                                                                                                                                                                                                                                  
spanList 1                                                                                                                                                                                                                                     
windowingFunction mean                                                                                                                                                                                                                         
color 40,40,120                                                                                                                                                                                                                                
altColor 120,40,40                                                              
```