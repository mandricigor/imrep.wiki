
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

Results are in _toyExample_ directory. This directory contains 2 files:

- toyExample.cdr3 - assembled CDR3 sequences and corresponding VDJ recombinations
- toyExample_unmapped_plus_immune.fastq - Reads prepared for ImReP analysis, composed of mapped reads from BCR/TCR loci and unmapped reads 


We expect you to get the following CDR3 sequences saved in _toyExample.cdr3 _

```
CDR3_AA_Seq	Chain_type	Read_count	V_chains	D_chains	J_chains
CAREGVVEYSSSSLALVCYYFDYW	IGH	4	IGHV3/OR16,IGHV1/OR15,IGHV3/OR1IGHD6	IGHJ4
CARDLVDIVATITVVLAEYFQHW	IGH	4	IGHV3/OR16,IGHV1/OR15,IGHV3/OR15	IGHD5	IGHJ4,IGHJ1
CARDTHVHGYSSGYRGYWYFDLW	IGH	17	IGHV3/OR16,IGHV1/OR15,IGHV3/OR15	IGHD6	IGHJ4,IGHJ2
CARLGTTGTTSGVSYFDYW	IGH	13	IGHV3/OR16,IGHV1/OR15,IGHV3/OR15	IGHD1	IGHJ4
CTRHVDTAMVTTYYYYYYYMDVW	IGH	18	IGHV3/OR16,IGHV1/OR15,IGHV3/OR15	IGHD5	IGHJ6,IGHJ4
CARGPTGITGTTNYYYYYGMDVW	IGH	21	IGHV3/OR16,IGHV1/OR15,IGHV3/OR15	IGHD1,IGHD1/OR15	IGHJ6
CARADVLAFLERLLYRFSTYYFDYW	IGH	2	IGHV3/OR16,IGHV1/OR15,IGHV3/OR1NA	IGHJ4
CVRGVVIGITGTTGRGEDYFDYW	IGH	13	IGHV3/OR16,IGHV1/OR15,IGHV3/OR15	IGHD1,IGHD1/OR15	IGHJ4,IGHJ3
```

