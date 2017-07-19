ImReP requires raw reads to be mapped. You can use any existing RNA-Seq aligner. 

For, example, to map RNA-Seq reads and save mapped and unmapped reads into a single BAM file, use this command. Note STAR needs to be installed on your machine

```
STAR --genomeDir /u/home/s/serghei/project/Homo_sapiens/genomeIndexSTAR/ --readFilesIn toyExample.fastq
```



