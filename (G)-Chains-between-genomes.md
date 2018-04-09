* Create chains from malSym1 to malGlo1:
```
lastdb malSym1.fa malSym1.fa
lastal malSym1.fa malGlo1.fa -E 1e-20 > malSym1MalGlo1.maf
maf-convert psl malSym1MalGlo1.maf > tmp.psl

# keep only alignments of length at least 100 in both sequences
perl -lane 'die unless @F==21; $s = $F[12]-$F[11]<100 || $F[16]-$F[15]<100; print unless $s' tmp.psl > tmp100.psl
pslToChain tmp100.psl tmp100.chain
# fix bad coordinates on reverse strand 
perl -lane 'if ($F[0] eq "chain" && $F[9] eq "-") { ($F[10],$F[11]) = ($F[8]-$F[11], $F[8]-$F[10]); print join(" ", @F) } else { print }' tmp100.chain > malSym1MalGlo1.chain
```

* Add chains to DB:
```
hgLoadChain malSym1 malSym1MalGlo1 malSym1MalGlo1.chain
```

* Add new track:
```
track malSym1MalGlo1
shortLabel malSym1-malGlo1
longLabel Chains from malSym1 to malGlo1
visibility dense
type chain malSymMalGlo
```
* Go to `/kentsrc/trackDb/` and `make alpha`