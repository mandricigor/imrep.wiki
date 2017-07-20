ImReP offers additional options. The basic ones are available via `imrep-bam.sh`. Other are available in imrep.py. We are working to integrate all option in `imrep-bam.sh`. 

For example, one can select the genome release the reads were mapped to using `-r` option

```
./imrep-bam.sh -r hg38 example/toyExample.bam
```

In case the chromosome names are of this type: chr1,chr2,... you need to use `-chr chr` option 
