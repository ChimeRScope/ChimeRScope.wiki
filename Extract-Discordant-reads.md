##  Extract Discordant reads

---

Prerequisites
Tophat/Tophat2: 

samtools

### Using Tophat pipeline as an example

- Tophat/Tophat2 outputs two bam files

**```accepted_hits.bam```** for aligned reads 

**```unmapped.bam```** for unmapped reads


samtools view -f 8 -b accepted_hits.bam > unmapped.bam
samtools cat -o merged_unmapped.bam unmapped.bam1 unmapped.bam
samtools sort -n merged_unmapped.bam unmapped_sorted
samtools view -F 256 -b unmapped_sorted.bam > unmapped_sorted_primary.bam