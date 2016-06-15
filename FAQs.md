##### ChimeRScope Sweeper does not give the right output. The fusion gene it reports is a sequence plus a gene. 

This could be a common issue caused by the use of STAR aligner. STAR aligner outputs unmapped reads with the read name slightly changed (i.e., in fastq files, each read name line have an extra code like *00* right after the read name, delimited by tab)

> @READNAME"**```TAB```**"00

ChimeRScope Sweeper reads the outputs from Scanner (also tab delimited) and it reads the 7th and 8th fields (as fusion partners) from **```raw_FESRs.txt```**. Using fastq files outputs from STAR, ChimeRScope Scanner will include the full string of the read name into its output file. The extra code with tab delimiter in front of it will push the gene ID fields to 8th and 9th fields. That is how it causes the bug. 

To solve this issue, simply run the following command for **```raw_FESRs.txt```**

>`cat raw_FESRs.txt | sed -e 's/\t00\t/\t/' > raw_FESRs.txt_temp; mv raw_FESRs.txt_temp raw_FESRs.txt`

Batch replacement. 

> \# e.g., Current directory <br>
> \# ./Sample1_ChimeRScope_out/raw_FESRs.txt <br>
> \# ./Sample2_ChimeRScope_out/raw_FESRs.txt <br>
> \# ./Sample3_ChimeRScope_out/raw_FESRs.txt <br>
> \# ./SampleX_ChimeRScope_out/raw_FESRs.txt <br>

CAUTION: this is one line command. 

>`for i in */raw_FESRs.txt; do cat $i | sed -e 's/\t00\t/\t/' > ${i}_temp; mv ${i}_temp $i; done`


