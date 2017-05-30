To assemble CDR3s from a mixture of mapped and unmapped reads, use `imrep4bam.sh`. Make sure the bam is sorted and indexed. We recommend mapping reads with any available RNA-Seq aligner. 

To sort bam file
```
samtools sort test.bam test_sort
```

To index:
```
samtools index test_sort.bam
```

In case samtools is not installed on your machine. You can use samtools release distributed with ImReP and located in ext. Just substitute the above `samtools` command with `/imrep/ext/samtools`

Given bam file, ImReP will extract reads mapped to B and T cell receptor loci and combine those with unmapped reads. This is the input for ImReP algorithm. 

For example for human bam file where the chromosomes names are 1,2,3,,.., you can use this command:


```
./imrep-bam.sh test.bam
```

The assembled CDR3s are saved in test directory

In case reads are mapped to hg38 build, use -r option as follows:

```
./imrep-bam.sh -r hg38 test.bam
```

In case names of chromosomes  in bam file are in the following format : chr1, chr2, ..., use -chr option as follows:

```
./imrep-bam.sh -r hg38 -chr chr test.bam
```

