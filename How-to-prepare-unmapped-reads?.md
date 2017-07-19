Some mapping tools produce partially-mapped reads (i.e. STAR). In case read is mapped to BCR or TCR genes and is partially mapped to V or J gene, such read may be used to assemble full-length CDR3 sequences. Considering only unmapped reads will result in missing such reads. 

We offer `imrep-bam.sh`, an ImReP wrapper allowing to extract reads mapped to BCR/BCR loci and unmapped reads from BAM file and perform immune profiling based on extracted reads. 

Given the bam file with mapped and unmapped reads, you can run ROP-ImReP using this command. 

```
./imrep-bam.sh example/toyExample.bam
```


You can use any existing RNA-Seq aligner. For, example, to map RNA-Seq reads and save mapped and unmapped reads into a single BAM file, use this STAR command. Note STAR needs to be installed on your machine

```
STAR --genomeDir /u/home/s/serghei/project/Homo_sapiens/genomeIndexSTAR/ --outSamUnmapped Within --outSAMtype BAM SortedByCoordinate --readFilesIn toyExample.fastq
```



