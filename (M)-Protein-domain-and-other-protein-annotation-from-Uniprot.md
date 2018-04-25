* Steps with (Local) postfix were executed on local machine. Others were executed on genomika server.

* Download .xml and .fasta files from http://www.uniprot.org/proteomes/UP000186303 and rename to desired names. For the purpose of this documentation we use `uniprot-proteome.xml` and `uniprot_malSym1.fasta`. (Local)

* Extract proteins info from database using `getRnaPred -peptides malSym1 ensGenesLocal 'all' proteins_malSym1.fa`.
  In our case `malSym1` is the db name and `ensGenesLocal` is the table containing genes information.

* Get proteins positions using `hgsql malSym1 -B -e "SELECT * FROM ensGenesLocal" > malSym1_gene_positions.txt`.

* Upload `uniprot_malSym1.fasta` file to your working directory on remove server e.g. using
  `scp uniprot_malSym1.fasta nickname@genomika.compbio.fmph.uniba.sk:/data/your_working_dir` (Local)

* Get correspondence between uniprot gene notation and local gene notation using `blat proteins_malSym1.fa uniprot_malSym1.fasta  -prot output_malSym1.psl`

* Create `taskM` directory inside local copy of [genomika-2017](https://github.com/fmfi-genomika/genomika-2017) repository in your local machine. Go to this directory and copy generated files (`malSym1_gene_positions.txt`, `output_malSym1.psl` ) from remove server e.g. using `scp nickname@genomika.compbio.fmph.uniba.sk:/data/your_working_dir/* .` (Local)

* Get mapping using
 `python3 taskM/../uniprot_scripts/parse_psl_matches.py output_malSym1.psl > mapping_malSym1.txt` (Local)

* Move downloaded `uniprot-proteome.xml` file to `taskM` folder (Local)

* Get positions of uniprot data segments in local gene notation using `python3 taskM/../uniprot_scripts/eval_uniprot_positions.py 'uniprot-proteome.xml' mapping_malSym1.txt malSym1_gene_positions.txt malSym1__uniprot`.
To include the **desciption tag** from xml file use `eval_uniprot_positions.py` script from https://github.com/fmfi-genomika/genomikaMalSym/blob/master/eval_uniprot_positions.py instead. (Local)

* Move generated files back to server (Local)
```
scp malSym1__uniprot_protein.bed nickname@genomika.compbio.fmph.uniba.sk:/data/your_working_dir
scp malSym1__uniprot_structure.bed nickname@genomika.compbio.fmph.uniba.sk:/data/your_working_dir
```

* Load data into db
```
hgLoadBed malSym1 uniprotStruct malSym1__uniprot_structure.bed -tab
hgLoadBed malSym1 uniprotAnnot malSym1__uniprot_protein.bed -tab
```

* Add track info to `/kentsrc/trackDb/malSym/malSym1/trackDb.ra`
```
track uniprotStruct
shortLabel uniProtStruct
longLabel uniProt/Structure annotation (Local)
group genes
visibility full
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
type bed 12
html uniprotStruct

track uniprotAnnot
shortLabel uniProtAnnot
longLabel uniProt Protein annotations (Local)
group genes
visibility full
autoScale Off
maxHeightPixels 128:36:16
graphTypeDefault Bar
gridDefault OFF
windowingFunction Mean
color 0,0,0
altColor 128,128,128
viewLimits 30:70
type bed 12
html uniprotAnnot
```

* Run `make alpha`
```
cd /kentsrc/trackDb
make alpha
```
