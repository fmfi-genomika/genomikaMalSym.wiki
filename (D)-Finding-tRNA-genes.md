3 steps are required to complete this task.

* ### Launch tRNAscan-SE software on fasta file of the gene.
    This is done by running a simple command: 
    `$ tRNAscan_SE FASTA_FILE.fa > output.out`
* ### Convert the output from the previous step using the [script](https://github.com/fmfi-genomika/genomika-2017/blob/master/rna/tRNAscan-SEtoBED.py) 
    run command: 
    `$ less output.out | python script.py > output.bed`
    Python3 is required to run this script
* ### Adding track to Genome Browser
    According to an article from last year [How to add track to DB and display it on page](https://github.com/fmfi-genomika/genomika-2017/wiki/How-to-add-track-to-DB-and-display-it-on-page) we add track to genome browser based on output.bed file.