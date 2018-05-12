## 1.
In the first step, we need to select proteins from both genomes using script from task (M)

`getRnaPred -peptides malSym1 ensGenesLocal 'all' proteins_malSym1.fa`

`getRnaPred -peptides malGlo1 ncbi_genes 'all' proteins_malGlo1.fa`

## 2.
In this step we take proteins fasta files created in first step and we prepare sequences for subsequent comparison and alignment using lastdb. Then we have to create alignments between malGlo and malSym.

To complete this step we use these two commands:

`lastdb -p malSym1 proteins_malSym1.fa`

`lastal -p BL62 malSym1 proteins_malGlo1.fa > haf.maf`

## 3.
Now we need to use script select_maf_alignments.py, which can be found in folder /data/proteinChains/ 
It helps us to filter strong matches with score greather then 200

`python3 select_maf_alignments.py haf.maf 200 > alignments_200.maf`

## 4.
Result of python script is necessary to convert into psl. format.
We use this command:

`maf-convert psl -p alignments_200.maf > pls.psl`

## 5.
In this step we download information about both genomes from database, involves proteins positions and lengths of chromosomes:

` hgsql malSym1 -B -e "SELECT chrom, size FROM chromInfo" > malSym1_chrom_lengths.txt
  hgsql malGlo1 -B -e "SELECT chrom, size FROM chromInfo" > malGlo1_chrom_lengths.txt
  hgsql malSym1 -B -e "SELECT * FROM ensGenesLocal" > malSym1_gene_positions.txt
  hgsql malGlo1 -B -e "SELECT * FROM ncbi_genes" > malGlo1_gene_positions.txt
`

## 6.
We need to convert downloaded data to genomic coordinates. For this purpose we use script /data/proteinChains/protein_psl_to_genome_psl.py

`python3 protein_psl_to_genome_psl.py malSym1_gene_positions.txt malGlo1_gene_positions.txt malSym1_chrom_lengths.txt malGlo1_chrom_lengths.txt  pls.psl > chains.psl`

## 7.

According to Task description we need to convert psl file into .chain format. Output of this conversion we can use to create our track.

`pslToChain chains.psl chains.chain`
`hgLoadChain malSym1 proteinChains chains.chain`




