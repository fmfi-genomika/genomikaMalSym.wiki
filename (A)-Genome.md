We want to add new organism Malassezia sympodialis.

We followed last year documentation, which may come in handy:

[Setting up YarLip](https://github.com/fmfi-genomika/genomika-2017/wiki/Setting-up-a-Yarrowia-lipolytica)

[Creating tracks](https://github.com/fmfi-genomika/genomika-2017/wiki/Basics-of-creating-tracks)

[Add track to DB](https://github.com/fmfi-genomika/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page)

If you want to replicate this process, follow these steps.

1. Download data from ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/900/149/145/GCA_900149145.1_Msy_ATCC_42132_Feb2016/GCA_900149145.1_Msy_ATCC_42132_Feb2016_genomic.fna.gz ,archive contains file `GCA_900149145.1_Msy_ATCC_42132_Feb2016_genomic.fna`

2. Create directory `malSym1`, in our `gbdb` directory, put `.fna` file there 
3. Prepare genome files:
```
cd /gbdb/malSym1
faToTwoBit GCA_900149145.1_Msy_ATCC_42132_Feb2016_genomic.fna malSym1.2bit
twoBitToFa malSym1.2bit malSym1.fa
hgFakeAgp -minContigGap=1 GCA_900149145.1_Msy_ATCC_42132_Feb2016_genomic.fna malSym1.agp
checkAgpAndFa malSym1.agp malSym1.2bit > checkagp.out
twoBitInfo malSym1.2bit stdout | sort -k2nr > chrom.size
mkdir -p bed/{chromInfo,gc5Base}
awk '{printf "%s\t%d\t/my/path/gbdb/malSym1/malSym1.2bit\n", $1, $2}' chrom.sizes > bed/chromInfo/chromInfo.tab
```

4. Make sure, you have properly set up `.hg.conf` in your `~/` directory. This file can be found in `/data/.hg.conf` and sets up a connection parameters to database. Then create new db with `hgsql -e "create database malSym1;" mysql`
5. Run following commands to load basic table structures:
```
hgsql malSym1 < /kentsrc/kent/src/hg/lib/grp.sql
hgLoadSqlTab malSym1 chromInfo /kentsrc/kent/src/hg/lib/chromInfo.sql ./bed/chromInfo/chromInfo.tab -notOnServer
```

6. Set up GC5Base track
```
hgGcPercent -wigOut -doGaps -file=stdout -win=5 -verbose=0 malSym1 malSym1.2bit | wigEncode stdin bed/gc5Base/gc5Base.{wig,wib}
hgGoldGapGl malSym1 malSym1.agp
mkdir html
mkdir wib
ln -s $( readlink -m bed ) wib/
hgLoadWiggle -pathPrefix=/gbdb/malSym1/wib malSym1 gc5Base bed/gc5Base/gc5Base.wig
```
7. add species to `hgcentral` database. Look on the other values inserted into the table and description of the tables to insert specific values to following tables. Taxonomy ID can be found at https://www.ncbi.nlm.nih.gov/taxonomy

```
hgsql hgcentral -e '
INSERT into dbDb values ("malSym1","2017/01/09","/gbdb/malSym1","M. sympodialis","LT671821.1:1000-2000",1,19017,"M. sympodialis","Malassezia sympodialis","/gbdb/malSym1/html/description.html",1,0,"Malassezia sympodialis ATCC 42132, https://www.ncbi.nlm.nih.gov/assembly/GCA_900149145.1/ ",76777);
insert into defaultDb values ("M. sympodialis","malSym1");
insert into genomeClade values ("M. sympodialis","other",50 );
```

8. go to directory `/kentsrc/trackDb`, add malSym1 into `makefile`,look for line `DBS =`,
update/create `trackDB.ra` in directory `/kentsrc/trackDb/malSym/malSym1/`, insert following lines:
```
track gcPercent
shortLabel GC Percent
longLabel Percentage GC in 5-Base Windows
group map
visibility full
spectrum on
type bed 4 +
```
