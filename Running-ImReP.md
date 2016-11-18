
##ImReP help message

In order to see ImReP help message, invoke

    $ python imrep.py -h

from the command line.

You should see the following on your screen:

`
usage: python2 imrep.py [-h] [-o OVERLAPLEN] [--noOverlapStep]
                        [-t CASTTHRESHOLD] [-c CHAINS]
                        reads_fastq output_clones

optional arguments:

  -h, --help            show this help message and exit


Necessary Inputs:

  reads_fastq           unmapped reads in .fastq format

  output_clones         output files with CDR3 clonotypes

Optional Inputs:

  -o OVERLAPLEN, --overlapLen OVERLAPLEN
                        overlap length between v and j

  --noOverlapStep       whether to execute overlap step with suffix trees

  -t CASTTHRESHOLD, --castThreshold CASTTHRESHOLD
                        threshold for CAST clustering algorithm

  -c CHAINS, --chains CHAINS
                        chains: comma separated values from
                        IGH,IGK,IGL,TRA,TRB,TRD,TRG
`

##Necessary parameters

* reads_fastq - file with RNA-Seq or TCR-(BCR-)-Seq reads in .fastq format. If the reads are paired, then you must ensure that they are stored in one file.

* output_clones - output file.

##Optional parameters

* -o OVERLAPLEN, --overlapLen OVERLAPLEN - the minimal length to consider between reads overlapping with a V gene and reads overlapping with a J gene. Default value is 10 amino acids. 

* --noOverlapStep - a binary flag used in case if the user does not want to run the second stage of the ImReP assembly.

* -t CASTTHRESHOLD - a custom parameter which controls the stringency of CDR3 clustering. Current version of ImReP uses [CAST](http://online.liebertpub.com/doi/abs/10.1089/106652799318274) clustering algorithm for building clonotypes. The default value is 0.2

* -c CHAINS, --chains CHAINS - comma separated value of chains to search for. The default value is IGH,IGK,IGL,TRA,TRB,TRD,TRG.
