To assemble CDR3s from a mixture of mapped and unmapped reads, use `imrep4bam.sh`. Make sure the bam is sorted and indexed. 

For example for human bam file where the chromosomes names are 1,2,3,,.., you can use this command:


```
./imrep4bam.sh test.bam
```

The assembled CDR3s are saved in test directory

In case reads are mapped to hg38 build, use -r option as follows:

```
./imrep4bam.sh -r hg38 test.bam
```

In case names of chromosomes  in bam file are in the following format : chr1, chr2, ..., use -chr option as follows:

```
./imrep4bam.sh -r hg38 -chr chr test.bam
```

