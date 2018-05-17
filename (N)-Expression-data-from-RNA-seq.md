**Goal:** display the results of measurement of expression (amount of mRNA) by RNA-seq

### Create bigwig from bam file
* Download bam files from [the site](https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-4589/)
* Use samtools to sort bam file 
```
samtools sort <input>.bam <output>.sorted.bam
```
* Now, create index file for bam files (.bai suffix) 
```
samtools index <input>.sorted.bam
```  
> this will create file with the name \<input\>.sorted.bam.bai
* Create raw wig file

```perl
samtools mpileup <input>.sorted.bam | perl -ne 'BEGIN{print "track type=wiggle_0 name=<input> description=<input>\n"};($c, $start, undef, $depth) = split; if ($c ne $lastC) { print "variableStep chrom=$c\n"; };$lastC=$c;next unless $. % 10 ==0;print "$start\t$depth\n" unless $depth<3;' > <output>.raw.wig
```
* Convert raw wig to wig
```
cat <input>.raw.wig | wigEncode stdin <output>.wig <output>.wib
```
* Convert wig to big wig
```
wigToBigWig <input>.wig chrom.size <output>.bw
```
> be sure that chromosome names from bam file are same as those in chrom.size
>
> in this case chromosome names were different
>
> since there are just 9 chromosomes it was renamed manually not with script
### Add big wig file to genome browser
* Inside hgsql run following commands

```sql
create table rnaSeq (fileName varchar(255) not null);
insert into rnaSeq values ('/location/<input>.bw');
```

* Edit trackDb.ra
```
track rnaSeq
shortLabel RNA-seq coverage
longLabel RNA-seq coverage
visibility dense
group rna
type bigWig 0 500
```