# Getting Access to MySQL

Copy file /data/.hg.conf to your directory! (this will allow database access)

Set rights:

    chmod og-rw <your_directory>/.hg.conf

Access malSym1 database:

    hgsql malSym1

# Running RepeatMasker on Genomika server

In the directory, where your malSym1.fa file is, run:

    RepeatMasker -xsmall malSym1.fa -species "fungi"

After RepeatMasker is done running, it will generate several files:

    malSym1.fa.cat  malSym1.fa.masked  malSym1.fa.out  malSym1.fa.tbl

# Loading track to browser
In the same directory, run:

    hgLoadOut malSym1 malSym1.fa.out

Track should now display in the browser.