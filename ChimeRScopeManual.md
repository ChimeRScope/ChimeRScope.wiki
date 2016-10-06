## User manual for ChimeRScope

[:arrow_down:] (https://github.com/ChimeRScope/ChimeRScope/wiki/ChimeRScopeManual#customize-your-own-library-files-hg38-as-an-example) Step 0: Customize GF-library 

[:arrow_down:] (https://github.com/ChimeRScope/ChimeRScope/wiki/ChimeRScopeManual#chimerscope-sweeper-predicts-fusion-candidates-from-fesrs) Step 1: ChimeRScope Scanner 

Snapshot:

> `java -Xmx40g -jar ChimeRScope.jar Scanner \`<br>
>	`-fq1 unmapped_1.fastq \`<br>
>	`-fq2 unmapped_2.fastq \`<br>
>	`-k 17 \`<br>
>	`-d 12 \`<br>
>	`-lib LIBPATH/PREFIX \`<br>
>	`-t 20 \`<br>
>	`-o chimeRScope_out `<br>

[:arrow_down:] (https://github.com/ChimeRScope/ChimeRScope/wiki/ChimeRScopeManual#customize-your-own-library-files-hg38-as-an-example) Step 2: ChimeRScope Sweeper 

Snapshot:

> `java -Xmx40g -jar ChimeRScope.jar Sweeper \`<br>
>	`-indir chimeRScope_out/ \`<br>
>	`-cc 0.2 \`<br>
>	`-mc 0.36 \`<br>
>	`-rn 2 \`<br>
>	`-lib LIBPATH/PREFIX `<br>

[:arrow_down:] (https://github.com/ChimeRScope/ChimeRScope/wiki/ChimeRScopeManual#manually-filtering-recommended-for-current-version) Step 3: Manual filtering 

Snapshot:

>`cd chimeRScope_out`<br>
>`cat raw_FESRs.txt_rawFusions.txt | awk '$5>=5 && $6<200 && $7<200 && $8=="PASS" && $9<200 && $10=="PASS" {print}' > finalFusions.txt`

[:arrow_down:] (https://github.com/ChimeRScope/ChimeRScope/wiki/ChimeRScopeManual#usage-for-chimerscope-examiner) Step 4: ChimeRScope Examiner

Snapshot:

> `java -Xmx10g -jar ChimeRScope.jar Examiner \`<br>
>	`-i finalFusions.txt \`<br>
>	`-indir ./ \`<br>
>	`-lib LIBPATH/PREFIX \`<br>
>	`-o chimeRScope_ExaminerOut `<br>




###  Gene Fingerprint library

---

#### Download links for pre-built GF-libraries

[NCBI RefSeq hg38 k17](https://docs.google.com/uc?export=download&confirm=yJAT&id=0B3_OXqkiNsjaLXlxVU5sZ0lkYzA)

===

#### Customize your own library files (hg38 as an example)

###### 1. Obtain gtf file with all mRNA entries.


- Download hg38 refseq gtf file from UCSC Table Browser [link](https://genome.ucsc.edu/cgi-bin/hgTables). 


>clade: **```Mammal```** genome: **```Human```** assembly: **```Dec. 2013 (GRCh38/hg38)```**

>group: **```Genes and Gene Predictions```**       track: **```RefSeq Genes```**

>table: **```refGene```**

>region: **```genome```**

>output format: **```GTF - gene transfer format```**

>output file: **```hg38.gtf```**

>file type returned: **```plain text```** (use gzip also works) 


- Extract all mRNA entries on chr1-22 chrX, chrY, ChrM from the gtf file using awk on linux. 

>`cat hg38.gtf | awk 'length($1)<=5 { print }' | grep "\"NM_" > hg38_mRNAs.gtf`

>**```length($1)<=5```** will only extract mRNAs on regular chromosomes of chr? and chr??, therefore, ALT_REF_LOCI related mRNA are also excluded. 




###### 2. Convert gtf to fasta sequences for all mRNAs using gtf_to_fasta from Tophat [link](https://ccb.jhu.edu/software/tophat/index.shtml).

- Download hg38 fasta file (same version as gtf file) from UCSC download [page](http://hgdownload.soe.ucsc.edu/downloads.html). Link for hg38.fa.gz click [here](http://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/)

>`##Unzip the file`<br>
>`gunzip hg38.fa.gz` 

- Convert gtf to fasta sequences for all mRNAs using gtf_to_fasta from Tophat

>`$TOPHAT_PATH/gtf_to_fasta hg38_mRNAs.gtf hg38.fa hg38_allmRNA.fa`


###### 3. Download file for refseq ID and gene symbol conversion. From USCS genome browser [link](https://genome.ucsc.edu/cgi-bin/hgTables). 

>clade: **```Mammal```** genome: **```Human```** assembly: **```Dec. 2013 (GRCh38/hg38)```**

>group: **```Genes and Gene Predictions```**       track: **```RefSeq Genes```**

>table: **```refGene```**

>region: **```genome```**

>output format: **```selected fields from primary and related tables```**

>output file: **```refseq2gs.txt```**

>file type returned: **```plain text```** (use gzip also works) 

Click **```get output```**

> under **```Select Fields from hg38.refGene```**

> Select only **```name```** and **```name2```**

Click **```get output```**

###### 4. Download gene family information from HGNC database (Optional/Recommended) [link](http://www.genenames.org/)

> Mouse over **```Downloads```** -> click **```Custom Downloads```**

> under **```Curated by the HGNC```**

> Make sure only to select **```RefSeq IDs```** and **```Gene Family ID```**.

> Uncheck all under **```Downloaded from external sources```**

> Default on all other cells

Click **```submit```** and save the file as **```geneFamily.txt```**


###### 5. Create k-mer library file by running ChimeRScope.jar Builder

Organize library files by parameters, e.g., create directory**```./GF_lib/homo_sapiens/```** (Example)

> `java -jar $PATH_TO_CRS/ChimeRScope.jar Builder \`<br>
> `-i hg38_allmRNA.fa \`<br>
> `-k 17 \`<br>
> `-id refseq2gs.txt \`<br>
> `-o ./GF_lib/homo_sapiens/hg38_mRNA_k17`<br>

it will creates three files, *.ids *.loc, *.lib. Refer to ChimeRScope [paper](link) for the selection of k.

###### 6. Link other files to the GF-library directory

> `ln -s hg38_allmRNA.fa ./GF_lib/homo_sapiens/hg38_mRNA_k17.fa`<br>
> `ln -s geneFamily.txt ./GF_lib/homo_sapiens/hg38_mRNA_k17.gf`

###### 7. Summary

Under **```./GF_lib/homo_sapiens/```**, it should contain 5 files with the same prefix. They are, 

> **```hg38_mRNA_k17.fa```**<br>
> **```hg38_mRNA_k17.gf```**<br>
> **```hg38_mRNA_k17.ids```**<br>
> **```hg38_mRNA_k17.lib```**<br>
> **```hg38_mRNA_k17.loc```**<br>

Create an empty gene family file **```hg38_mRNA_k17.gf```** if not intent to use gene family filter. 

Pass the GF-library to ChimeRScope.jar by specify the directory and the prefix of the library. e.g.,

> `-lib ./GF_lib/homo_sapiens/hg38_mRNA_k17`

---

####  Extract Discordant reads

###### Prerequisites

[Tophat/Tophat2](https://ccb.jhu.edu/software/tophat/index.shtml)

[samtools](http://samtools.sourceforge.net/)

[bedTools](http://bedtools.readthedocs.io/en/latest/content/tools/bamtofastq.html)

###### Using **Tophat** pipeline as an example

- Tophat/Tophat2 outputs two bam files. 

**```accepted_hits.bam```** and **```unmapped.bam```** 

- Extract reads that are not properly mapped as pairs (**-F 2**) using **samtools**

> `samtools view -F 2 -b accepted_hits.bam > unmapped1.bam`

- Combine **```unmapped1.bam```** and **```unmapped.bam```**, sort by read name (**-n**)

> `samtools cat -o merged_unmapped.bam unmapped1.bam unmapped.bam`<br>
> `samtools sort -n merged_unmapped.bam unmapped_sorted`<br>

- Remove repeat reads (**-F 256**: discard all reads that are not primary alignment)

> `samtools view -F 256 -b unmapped_sorted.bam > unmapped_sorted_primary.bam`

- Use **```bamToFastq```** from **bedTools**

> `bamToFastq -i unmapped_sorted_primary.bam -fq unmapped_1.fastq -fq2 unmapped_2.fastq`

**```unmapped_1.fastq```** and **```unmapped_2.fastq```** will be the input reads for **ChimeRScope Scanner**

---

####  Usage for ChimeRScope Scanner


###### ChimeRScope Scanner identifies Fusion Event Supporting Reads from the k-mer composition of the paired-end reads. 

> `java -Xmx40g -jar ChimeRScope.jar Scanner \`<br>
>	`-fq1 unmapped_1.fastq \`<br>
>	`-fq2 unmapped_2.fastq \`<br>
>	`-k 17 \`<br>
>	`-d 12 \`<br>
>	`-lib hg38_mRNA_k17 \`<br>
>	`-t 20 \`<br>
>	`-o chimeRScope_out `<br>

######Example output format (tab-delimited text file)

ChimeRScope Scanner outputs a file named **```raw_FESRs.txt```** under **```chimeRScope_out```** (by default, unless specified using **```-o```**) directory

| MaxScore_read1 | Weightage_Gene(s)1 | MaxScore_read2 | Weightage_Gene(s)2 | ReadName | PE_read | Gene(s)1       | Gene(s)2 |
| ------------- |:-------------:| -----:|-----:|-----:|-----:|-----:|-----:|
| 85      | 128.36337 | 85 | 0.0 | @Read_00001 | [SEQ1]X[SEQ2] | [BCR] | [ ] |
| 85      | 96.64947 | 85 | 11.598286 | @Read_00002 | [SEQ1]X[SEQ2] | [BCR] | [ABL1] |
| 85      | 85.16238 | 85 | 5.535883 | @Read_00003 | [SEQ1]X[SEQ2] | [BCR] | [ABL1, ABL2] |
---

####  Usage for ChimeRScope Sweeper


###### ChimeRScope Sweeper predicts fusion candidates from FESRs 

## Note! -i is designed for Galaxy server version.

> `java -Xmx40g -jar ChimeRScope.jar Sweeper \`<br>
>	`-indir chimeRScope_out/ \`<br>
>	`-cc 0.2 \`<br>
>	`-mc 0.36 \`<br>
>	`-rn 2 \`<br>
>	`-lib [PATH2LibRoot]/hg38_mRNA_k17 `<br>

######Example output format

ChimeRScope Sweeper outputs two files

>	**```FESRs_fasta.obj```** <br>
>	**```raw_FESRs.txt_rawFusions.txt```**<br>

The first file is a binary file with all the FESRs sequences, which will be used for ChimeRScope Examiner. The second file, **```raw_FESRs.txt_rawFusions.txt```**, shows the list of the fusion candidates. It is a tab-delimited file with following information.

In **```raw_FESRs.txt_rawFusions.txt```**: 

| FusionGene(G1&G2) | ConfidentScore | FESR_MaxScore | FESR_MinScore | NumberOfFESRs | Gene1_count | Gene2_count       | Homology | AlignmentScore | Distance_ReadThrough | InReferenceList |
| ------------- |:-------------:| -----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|
| Field1 | Field2 | Field3 | Field4 | Field5 | Field6 | Field7 | Field8 | Field9 | Field10 | Field11 |
| PLK3&TBCK | 0.7989492 | 0.7226421 | 0.20027153 | 13 | 1 | 1 | PASS | 29 | PASS | TRUE |
| FOSL2&PCSK6 | 0.7622937 | 0.7454404 | 0.33540305 | 4 | 1 | 1 | PASS | 42 | PASS | TRUE |
| NXNL2&ZNF284 | 0.50210005 | 0.44459563 | 0.24193585 | 4 | 1 | 1 | PASS | 33 | PASS | TRUE | 
| ELOVL5&SF3B6 | 0.9613663 | 0.7704665 | 0.20414203 | 123 | 1 | 1 | PASS | 28 | PASS | TRUE |
| ATG7&SNTG2 | 0.8318473 | 0.81098264 | 0.23347028 | 8 | 1 | 1 | PASS | 31 | PASS | TRUE |


Some fields will be removed in the future version of ChimeRScope and the list will be automatically filtered. The current version lists all the fields for debugging purpose. We recommend that users should use **```awk```** (linux) or **```excel```** to further filter this list. 

---

####  Manually filtering (Recommended for current version)

Example code: 

>`cd chimeRScope_out/`

>`cat raw_FESRs.txt_rawFusions.txt | awk '$5>=5 && $6<200 && $7<200 && $8=="PASS" && $9<200 && $10=="PASS" {print}' > finalFusions.txt`

The **```awk```** example code above suggest the final fusions should have more than 5 FESRs (**```$5>=5```**, read number filter), with the counts of each fusion partner less than 200 times (**```$6<200 && $7<200```**, adapter contamination filters). Genes from the same gene family will also be filtered out (**```$8=="PASS"```**, gene family filter). The alignment score should be less than 200 bits (**```$9<200```**, filter-out false positives caused by similar sequences). NCBI BLAST defines that results with alignment scores more than 100 for long sequences as significant results. We choose a larger score (200) to prevent filtering out true fusions. The last filter in 10th column checks the chromosomal distance of two genes. We filter out potential read-throughs use this filter (**```$10=="PASS"```**). 

---

####  Usage for ChimeRScope Examiner


###### ChimeRScope Examiner performs post analysis for fusion junction sequences and graphical outputs 

Run this command under **```chimeRScope_out/```**, or change the input files **```-i```** and **```-indir```** accordingly. 

> `java -Xmx10g -jar ChimeRScope.jar Examiner \`<br>
>	`-i finalFusions.txt \`<br>
>	`-indir ./ \`<br>
>	`-lib [PATH2LibRoot]/hg38_mRNA_k17 \`<br>
>	`-o chimeRScope_ExaminerOut `<br>

ChimeRScope Sweeper outputs several files under **```chimeRScope_ExaminerOut```** (unless specified with other names using **```-o```**) 

>	**```examiner_alignResult.txt```** <br>
>	**```examiner_fusionSeqs.txt```**<br>
>	**```examiner_finalResult.txt```**<br>
>	**```svgFigures.zip```**<br>
>	**```svgFigures```** **[directory]**<br> 


- **```examiner_alignResult.txt```** shows alignment results for all FESRs. We plan to replace this file in the future: 

One line example: 

| R_1759;false;TMEM82;NM_001013641;true;false;false;14-1;75;230-243;0;23;241	241	G	A |
| ------------- |

Delimiter of the text file is ";". Each field is shown as follows,

| FieldIndex | Example | Meaning |
| ------------- |:-------------:| -------------:| 
| 1 | R_1759 | ReadName |
| 2 | false | Original direction of the gene. true=forward/sense, false=reverse/antisense |
| 3 | TMEM82 | Official gene symbol |
| 4 | NM_001013641 | RefSeq ID |
| 5 | true | isRead1? true=read1, false=read2 |
| 6 | false | isReversed? true=mapped to reverse direction (not reverse-complement) |
| 7 | false | same strand as field 2? true=mapped to same strand | 
| 8 | 14-1 | match coordinates in the read, from 14 to 1 |
| 9 | 75 | length of the read, 75 |
| 10 | 230-243 | match coordinates in the transcript |
| 11 | 0 | deprecated | 
| 12 | 23 | alignment score | 
| 13 | 241	241	G	A | variation list, separated by ";" |


- **```examiner_fusionSeqs.txt```** contains sequences near fusion junctions for selected fusion genes (based on option **```-i```**). It is a tab-delimited text file. First field is the name of the fusion gene **```[Gene1&Gene2]```**. The second field is the fusion sequences near each side of the fusion junction (~ +/-100bp), separated by "|||" (Gene1_100bp|||Gene2_100bp). 


- **```examiner_finalResult.txt```** outputs the fusion gene in table format (tab-delimited)

| ConfidentScore | NumberOfFESRs | Gene1 | Gene1_chr | Gene1_fusionPoint | Gene1_fuseSide | Gene1_trans | Gene2 | Gene2_chr | Gene2_fusionPoint | Gene2_fuseSide | Gene2_trans |
| ------------- |:-------------:| -----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|
| 0.798956 | 14 | PLK3 | chr1 | 44802955 | 5p | [NM_004073] | TBCK | chr4 | 106231779 | 3p | [NM_033115, NM_001163436, NM_001163435, NM_001290768] | 

- **```svgFigures.zip```** is the zipped file for **```svgFigures```** directory. **```svgFigures```** contains all svg figures for all fusion genes in the **```examiner_finalResult.txt```**

Example SVG image [HNRNPM_VAV1.svg](https://cdn.rawgit.com/ChimeRScope/ChimeRScope/master/HNRNPM_VAV1.svg). Open it with Chrome or other internet explore that supports SVG format. 
