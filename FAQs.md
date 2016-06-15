1. ChimeRScope Sweeper does not give the right output. The fusion gene it reports is a sequence plus a gene. 

This could be a common issue caused by the use of STAR aligner. STAR aligner outputs unmapped reads with the read name slightly changed (i.e., in fastq files, each read name line have an extra code like *00* right after the read name, delimited by tab)

> @READNAME"**```TAB```**"00

