In the folder called _example_ you can find a toy examples




 fasta file. It contains a simulated Illumina paired-end reads dataset. To run ImReP use the following command:

    $ python imrep.py example/simulated.IGH.fa.gz output.txt

On the screen the following informative message must appear:

    Starting ImReP-0.1
    2455 partial-V CDR3 found
    2748 partial-J CDR3 found
    28 full CDR3 found
    Done. Bye-bye



```
imrep-bam.sh toy_example.bam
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
Results are in toy_example
DONE!
```
