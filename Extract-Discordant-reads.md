##  Extract Discordant reads

---

### Prerequisites

[Tophat/Tophat2](https://ccb.jhu.edu/software/tophat/index.shtml)

[samtools](http://samtools.sourceforge.net/)

[bedTools](http://bedtools.readthedocs.io/en/latest/content/tools/bamtofastq.html)

### Using **Tophat** pipeline as an example

- Tophat/Tophat2 outputs two bam files. 

**```accepted_hits.bam```** and **```unmapped.bam```** 

- Extract reads with mate unmapped (**-f 8**) using **samtools**

> `samtools view -f 8 -b accepted_hits.bam > unmapped1.bam`

- Combine **```unmapped1.bam```** and **```unmapped.bam```**, sort by read name (**-n**)

> `samtools cat -o merged_unmapped.bam unmapped.bam1 unmapped.bam`<br>
> `samtools sort -n merged_unmapped.bam unmapped_sorted`<br>

- Remove repeat reads (**-F 256**: discard all reads that are not primary alignment)

> `samtools view -F 256 -b unmapped_sorted.bam > unmapped_sorted_primary.bam`

- Use **```bamToFastq```** from **bedTools**

> `bamToFastq -i unmapped_sorted_primary.bam -fq unmapped_1.fastq -fq2 unmapped_2.fastq`

**```unmapped_1.fastq```** and **```unmapped_2.fastq```** will be the input reads for **ChimeRScope [Scanner](https://github.com/YouLiBioinfo/ChimeRScope/wiki/ChimeRScope_Scanner)**
