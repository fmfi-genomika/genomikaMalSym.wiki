We want to display differences between different strains of the same specie, our reference strain is `ATCC 42132`, for comparison we are using strains `KS004`,`KS024`,`KS292`,`KS327`,`ATCC44340`,`ATCC96806`.

For each strain, we downloaded assembly file from [https://www.ncbi.nlm.nih.gov/genome/genomes/16894](https://www.ncbi.nlm.nih.gov/genome/genomes/16894)

Then, we followed notes from last year [https://github.com/fmfi-genomika/genomika-2017/wiki/Strain-comparison](https://github.com/fmfi-genomika/genomika-2017/wiki/Strain-comparison)

We compared each strain to reference strain using [C-sibelia](http://bioinf.spbau.ru/sibelia), creating Variant Call File `.vcf`. 

`./C-Sibelia.py malSym1.fa <strain_to_compare>.fna -v <strain_to_compare>.vcf `

Next, we compress each VCF to obtain `.vcf.gz` :

`bgzip <strain_to_compare>.vcf`

Next step, create index file for each compressed file

`tabix -p vcf <strain_to_compare>.vcf.gz` 

We put resulting `.vcf.gz` and `.vcf.gz.tbi` in directory `/gbdb/malSym1/strain_difference/`, and add `diff_` before their name.
For each strain, we create table with reference:

```
hgsql malSym1 -e "CREATE TABLE diff_<strain_to_compare> (fileName varchar(255) not null);"
hgsql malSym1 -e "INSERT INTO diff_<strain_to_compare> values ('/gbdb/malSym1/strain_difference/diff_<strain_to_compare>.vcf.gz');"

```

In trackDb.ra, create one track for each strain, and one parent strain.

```
track strain_difference
compositeTrack on
type vcfTabix
shortLabel StrainDifference 
longLabel Difference of main strain ATCC 42132 against strain KS004, KS024, KS292, KS327, ATCC96806, ATCC44340
group varRep
visibility hide

#subtracks
track diff_KS004
parent strain_difference on
shortLabel diff_KS004
longLabel diff_KS004 strain
visibility hide
type vcfTabix
group varRep
#parent strain_difference


track diff_KS024
parent strain_difference on
shortLabel diff_KS024
longLabel diff_KS024 strain
visibility hide
type vcfTabix
group varRep

```