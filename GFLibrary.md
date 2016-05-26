## This page provides links for pre-built library files and instructions for create customized GF-libraries

---

## Download links for pre-built GF-libraries


---

## Customize your own library files (hg38 as an example)

1. Download hg38 refseq gtf file from UCSC Table Browser [link](https://genome.ucsc.edu/cgi-bin/hgTables). 

Select 

clade: {Mammal}    genome: Human    assembly: Dec. 2013 (GRCh38/hg38)

group: Genes and Gene Predictions    track: RefSeq Genes

table: refGene

region: genome

output format: GTF - gene transfer format

output file: hg38_allmRNA.gtf

file type returned: plain text (use gzip also works) 


Extract all mRNA entries from the gtf file. ALT_REF_LOCI related mRNA are also excluded. length($1)<=5 will only extract mRNAs on regular chromosomes of chr? and chr??


