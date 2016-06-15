1. ChimeRScope Sweeper does not give the right output. The fusion gene it reports is a sequence plus a gene. 

This could be a common issue caused by the use of STAR aligner. STAR aligner outputs unmapped reads with the read name slightly changed. When we tested STAR aligner, STAR outputs the read name as followed

 \2002@READNAME\t00

