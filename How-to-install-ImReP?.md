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
usage: python2 imrep.py [-h] [--fastq] [-s SPECIES] [-o OVERLAPLEN]
                        [--noOverlapStep] [--extendedOutput] [-c CHAINS]
                        [--noCast] [-f FILTERTHRESHOLD]
                        [--minOverlap1 MINOVERLAP1]
                        [--minOverlap2 MINOVERLAP2] [--misMatch1 MISMATCH1]
                        [--misMatch2 MISMATCH2]
                        reads_file output_clones

optional arguments:
  -h, --help            show this help message and exit

Necessary Inputs:
  reads_file            unmapped reads in .fasta (default) or .fastq (if flag
                        --fastq is set) format
  output_clones         output file with CDR3 clonotypes

Optional Inputs:
  --fastq               a binary flag used to indicate that the input file
                        with unmapped reads is in fastq format
  -s SPECIES, --species SPECIES
                        species (human or mouse, default human)
  -o OVERLAPLEN, --overlapLen OVERLAPLEN
                        the minimal length to consider between reads
                        overlapping with a V gene and reads overlapping with a
                        J gene. Default value is 5 amino acids.
  --noOverlapStep       a binary flag used in case if the user does not want
                        to run the second stage of the ImReP assembly.
  --extendedOutput      extended output: write information read by read
  -c CHAINS, --chains CHAINS
                        chains: comma separated values from
                        IGH,IGK,IGL,TRA,TRB,TRD,TRG
  --noCast              specify this option if you want to disable CDR3
                        clustering
  -f FILTERTHRESHOLD, --filterThreshold FILTERTHRESHOLD
                        filter out clonotypes with readcount less or equal
                        than filterThreshold (remove outliers), default is 1

Advanced Inputs:
  --minOverlap1 MINOVERLAP1
                        minimal overlap between the reads and A) the left part
                        of V gene (before C amino acid) and B) the right part
                        of J gene (after W for IGH and F for all other
                        chains), default is 4
  --minOverlap2 MINOVERLAP2
                        minimal overlap between the reads and A) the right
                        part of V gene (after C amino acid) and B) the left
                        part of J gene (before W for IGH and F for all other
                        chains), default is 1
  --misMatch1 MISMATCH1
                        maximal number of mismatches between the reads and A)
                        the left part of V gene (before C amino acid) and B)
                        the right part of J gene (after W for IGH and F for
                        all other chains), default is 2
  --misMatch2 MISMATCH2
                        maximal number of mismatches between the reads and A)
                        the right part of V gene (after C amino acid) and B)
                        the left part of J gene (before W for IGH and F for
                        all other chains), default is 2
```

