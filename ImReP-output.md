
ImReP output is tab separated file consisting of the following fields:

* CDR3 amino acid sequence (we refer to it as clonotype)

* Read count supporting the clonotype

* V gene

* D gene

* J gene

Also, for an extended output of ImReP, please run the following command:

    $ python imrep.py unmappedReads.fastq output.txt --extendedOutput

Two additional files will be generated:

* full_cdr3.txt - full CDR3 output

* partial_cdr3.txt - partial CDR3 output, i.e. reads having intersecting either a V or a J gene

Both files provide information for each read, i.e. for each read the user can trace CDR3 region it comes from.