**Goal**: align multiple genomes from different organisms to our genome (malSym).

# Download Data

This is basically task I.
Download fasta files for all organisms which you want to align:  

- [M. pachydermatis](https://www.ncbi.nlm.nih.gov/genome/39880)
ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/001/278/385/GCF_001278385.1_MalaPachy/GCF_001278385.1_MalaPachy_genomic.fna.gz

- [M. nana](https://www.ncbi.nlm.nih.gov/genome/39879)
ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/001/600/835/GCA_001600835.1_JCM_12085_assembly_v001/GCA_001600835.1_JCM_12085_assembly_v001_genomic.fna.gz

- [M. equina](https://www.ncbi.nlm.nih.gov/genome/39874)
ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/001/264/685/GCA_001264685.1_ASM126468v1/GCA_001264685.1_ASM126468v1_genomic.fna.gz

- [M. caprae](https://www.ncbi.nlm.nih.gov/genome/39872)
ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/001/264/625/GCA_001264625.1_ASM126462v1/GCA_001264625.1_ASM126462v1_genomic.fna.gz

- [M. dermatis](https://www.ncbi.nlm.nih.gov/genome/39873)
ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/001/600/775/GCA_001600775.1_JCM_11348_assembly_v001/GCA_001600775.1_JCM_11348_assembly_v001_genomic.fna.gz

- [M. restricta](https://www.ncbi.nlm.nih.gov/genome/702)
ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/001/264/725/GCA_001264725.1_ASM126472v1/GCA_001264725.1_ASM126472v1_genomic.fna.gz

**We recommend renaming the downloaded files to their respective organism abbreviations (e.g. malRes.fa)**

# Phylogenetic Tree

We extracted the phylogenetic tree of related species from [this figure (on the right)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4634964/figure/pgen.1005614.g003/) in Newick format with commas replaced by spaces.

```
TREE="((malRes1 malGlo1) ((((malSym1 (malDer1 malCap1)) malEqu1) malNana1) malPac1))"
```

# Create the Alignment

**Input:** Fasta files for each organism named in the format `name.fa`.

List of our organisms:
```
ORGS="malSym1 malGlo1 malRes1 malDer1 malCap1 malEqu1 malNana1 malPac1"
```

Extract each of the genomes and run it through a preprocessing script, that makes sure it is in the correct format for TBA program. For example:
```
for name in `echo $ORGS`; do
        ./preprocFa.pl ${name} < ${name}.fa > ${name}
done
```

Next we run a script, that generates a tasklist for the alignment. The -F argument should be the name of your reference organism:
```
REF="malSym1"
all_bz - F=$REF "${TREE}" > tasklist

perl -lane 'print "binqsub -N R-$. \"$_\""' tasklist > paralel_tasks
```

Since some tasks in the created tasklist are dependent on other, we need to split them into two groups that will be queued separately.
```
grep "blastzWrapper" paralel_tasks > blast_tasks
grep "single_cov2" paralel_tasks > cov_tasks
```

Now we can run the tasks. Since they take a lot of time, we recommend running them on compbio cluster. First, run
`bash blast_tasks`

And only after they all finished, run 
`bash cov_tasks`

Again, wait until the tasks complete and then run
```bash
binqsub -N R-tba "tba \""${TREE}"\" *.sing.maf tmp.maf"
```
Order the species:
```
echo $ORGS | tr ' ' '\n' > order.list
mafOrder tmp.maf order.list tmp2.maf
mafFilter -needComp=$REF -minRow=1 tmp2.maf >tmp3.maf
```
Split MAF into chromosomes and sort every chromosome:
```
mafSplit -byTarget -useHashedName=16 ignore_arg aln-parts/ tmp3.maf
mkdir new-aln-parts
for f in aln-parts/*; do maf_sort $f $REF > new-$f; done;
```
Merge back into a single file:
```
cat new-aln-parts/* | grep -v eof > aln.maf
```
## Possible Problem

The MAF file sometimes contains characters such as 'DKMRSWY' in the alignment. I don't know why. It is not protein alignment so it does comply with [MAF specs](http://genome.ucsc.edu/FAQ/FAQformat.html#format5). You can remove them by using [this script](https://github.com/fmfi-genomika/genomikaMalGlo/blob/master/replace_bad_chars.py).

# Create the Track

Load the data into database:
```
hgLoadMafSummary malSym1 malSymMultAlignLocal aln.maf
hgLoadMaf malSym1 malSymMultAlignLocal
```
Add this configuration to `trackDb.ra`:
```
track malSymMultAlignLocal
shortLabel Multiz Alignment (L)
longLabel malSym Alignment (Local)
group compGeno
speciesOrder malGlo1 malCap1 malDer1 malEqu1 malNana1 malPac1 malRes1
visibility dense
color 0,0,255
type wigMaf
viewLimits 0:1
autoScale off
maxHeightPixels 50:50:11
html malSymMultAlignLocal
```
**Warning**: speciesOrder should NOT contain the reference organism name. The line speciesOrder contains all the organisms that were used in multiple alignment except the reference one.

```
make alpha
```