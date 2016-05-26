##  Gene Fingerprint library

---

### Download links for pre-built GF-libraries


===

### Customize your own library files (hg38 as an example)

##### 1. Obtain gtf file with all mRNA entries.


- Download hg38 refseq gtf file from UCSC Table Browser [link](https://genome.ucsc.edu/cgi-bin/hgTables). 


>clade: **```Mammal```** genome: **```Human```** assembly: **```Dec. 2013 (GRCh38/hg38)```**

>group: **```Genes and Gene Predictions```**       track: **```RefSeq Genes```**

>table: **```refGene```**

>region: **```genome```**

>output format: **```GTF - gene transfer format```**

>output file: **```hg38_Allrefseq.gtf```**

>file type returned: **```plain text```** (use gzip also works) 


- Extract all mRNA entries on chr1-22 chrX, chrY, ChrM from the gtf file using awk on linux. 

>`cat hg38_Allrefseq.gtf | awk 'length($1)<=5 { print }' | grep "\"NM_" > hg38_mRNAs.gtf`

>length($1)<=5 will only extract mRNAs on regular chromosomes of chr? and chr??, therefore, ALT_REF_LOCI related mRNA are also excluded. 
