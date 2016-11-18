
##ImReP help message

In order to see ImReP help message, invoke

    $ python imrep.py -h

from the command line.

You should see the following on your screen:

`
> usage: python2 imrep.py [-h] [-o OVERLAPLEN] [--noOverlapStep]
>                         [-t CASTTHRESHOLD] [-c CHAINS]
>                         reads_fastq output_clones

> optional arguments:
>   -h, --help            show this help message and exit

> Necessary Inputs:
>   reads_fastq           unmapped reads in .fastq format
>   output_clones         output files with CDR3 clonotypes

> Optional Inputs:
>   -o OVERLAPLEN, --overlapLen OVERLAPLEN
>                         overlap length between v and j
>   --noOverlapStep       whether to execute overlap step with suffix trees
>   -t CASTTHRESHOLD, --castThreshold CASTTHRESHOLD
>                         threshold for CAST clustering algorithm
>   -c CHAINS, --chains CHAINS
>                         chains: comma separated values from
>                         IGH,IGK,IGL,TRA,TRB,TRD,TRG
`

##Necessary parameters


##Optional parameters

