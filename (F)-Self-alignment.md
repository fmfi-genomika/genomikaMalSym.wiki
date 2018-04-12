```
lastdb malSym1.fa malSym1.fa
lastal malSym1.fa malSym1.fa -E 1e-20 > self.maf
maf-convert psl self.maf > tmpC.psl
```

* Filter out trivial self-alignments as well as alignments shorter than 100bp in one of the two sequences or with identity less than 0.9
```
perl -lane 'die unless @F==21; $s=($F[9] eq $F[13] && $F[10]==$F[12] && $F[11]==0); $s = $s || $F[12]-$F[11]<100 || $F[16]-$F[15]<100 || $F[0]<0.9*($F[0]+$F[1]+$F[2]+$F[3]+$F[5]+$F[7]); print unless $s' tmpC.psl > tmpC100_90.psl
```

```
pslToChain tmpC100_90.psl tmpC100_90.chain
```

* Another chain for alignments with at least 70% identity and length at least 300bp
```
perl -lane 'if ($F[0] eq "chain" && $F[9] eq "-") { ($F[10],$F[11]) = ($F[8]-$F[11], $F[8]-$F[10]); print join(" ", @F) } else { print }' tmpC100_90.chain > self100_90.chain
perl -lane 'die unless @F==21; $s=($F[9] eq $F[13] && $F[10]==$F[12] && $F[11]==0); $s = $s || $F[12]-$F[11]<300 || $F[16]-$F[15]<300 || $F[0]<0.7*($F[0]+$F[1]+$F[2]+$F[3]+$F[5]+$F[7]); print unless $s' tmpC.psl > tmpC300_70.psl
```

```
pslToChain tmpC300_70.psl tmpC300_70.chain
```
* Fix bad coordinates on reverse strand 
```
perl -lane 'if ($F[0] eq "chain" && $F[9] eq "-") { ($F[10],$F[11]) = ($F[8]-$F[11], $F[8]-$F[10]); print join(" ", @F) } else { print }' tmpC300_70.chain > self300_70.chain
```
* Add chains to DB:
```
hgLoadChain malSym1 selfChain100_90 self100_90.chain
hgLoadChain malSym1 selfChain300_70 self300_70.chain
```

* Add this to `trackDb.ra`:
```
track selfChain100_90
shortLabel Self aln90
longLabel Self alignments with length >100bp, identity >90%
group varRep
type chain malSym1

track selfChain300_70
shortLabel Self aln70
longLabel Self alignments with length >300bp, identity >70%
group varRep
type chain malSym1
```
