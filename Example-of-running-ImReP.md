
Run ImReP analysis by a single command 

```
./imrep-bam.sh example/toyExample.bam 
```

Toy example with mapped and unmapped reads (.BAM) is provided in _example_ directory. 

On the screen the following informative message to appear:

```
[M::bam2fq_mainloop] processed 100 reads
-->Human BCR and TCR annotations are used
-->Release hg19
[M::bam2fq_mainloop] processed 79 reads
[M::bam2fq_mainloop] processed 0 reads
[M::bam2fq_mainloop] processed 0 reads
[M::bam2fq_mainloop] processed 0 reads
[M::bam2fq_mainloop] processed 0 reads
[M::bam2fq_mainloop] processed 0 reads
Number of mapped reads extracted from BCR and TCR loci : 79
Number of unmapped reads extracted: 100
Merging mapped reads from BCR/TCR loci and unmapped reads ...
In total 179 reads were available for ImReP analysis
Profile all chains : IGH,IGK,IGL,TRA,TRB,TRD,TRG
Starting ImReP-0.6 (developped by Igor Mandric, Serghei Mangul)


 _                          
(_)_ __ ___  _ __ ___ _ __  
| | '_ ` _ \| '__/ _ \ '_ \ 
| | | | | | | | |  __/ |_) |
|_|_| |_| |_|_|  \___| .__/ 
                     |_|    


10 partial-V CDR3 found
0 partial-J CDR3 found
8 full CDR3 found:
	- 8 of type IGH
	- 0 of type IGK
	- 0 of type IGL
	- 0 of type TRA
	- 0 of type TRB
	- 0 of type TRD
	- 0 of type TRG
Done. Bye-bye
Results are in toyExample
DONE!
```

Results are in _toyExample_ directory. Directory contains 2 files

- toyExample.cdr3 - assembled CDR3 sequences and corresponding VDJ recombinations
- toyExample_unmapped_plus_immune.fastq - Reads prepared for ImReP analysis, composed of mapped reads from BCR/TCR loci and unmapped reads 




