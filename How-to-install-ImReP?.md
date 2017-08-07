ImReP is written in ([Python 2.7](https://www.python.org/)) programming language. 

Download ImReP using
```
git clone https://github.com/mandricigor/imrep.git
```

and install it from the base directory
```
cd imrep
./install.sh
```


It will install the following dependencies:

* [Biopython](http://biopython.org/)
* [IntervalTree](https://pypi.python.org/pypi/intervaltree/2.0.4)
* [jellyfish](https://pypi.python.org/pypi/jellyfish)
* [NumPy](http://www.numpy.org/)
* [NetworkX](https://networkx.github.io/)
* [SuffixTree](http://www.daimi.au.dk/%7Emailund/suffix_tree.html)

In order to check that ImReP is installed properly, run from your command line.
    
    $ python imrep.py -h

You should see this help message. Please note that most probably you will need `imrep-bam.sh`, a wrapper to run ImReP for bam file with mapped and unmapped reads. `imrep.py` works only for FASTQ file. 


```
usage: python2 imrep.py [-h] [--fastq] [--bam] [--chrFormat2] [--hg38]
                        [-a ALLREADS] [--digGold] [-s SPECIES] [-o OVERLAPLEN]
                        [--noOverlapStep] [--extendedOutput] [-c CHAINS]
                        [--noCast] [-f FILTERTHRESHOLD]
                        [--minOverlap1 MINOVERLAP1]
                        [--minOverlap2 MINOVERLAP2] [--misMatch1 MISMATCH1]
                        [--misMatch2 MISMATCH2]
                        reads_file output_clones
python2 imrep.py: error: too few arguments
```

