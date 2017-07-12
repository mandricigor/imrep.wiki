## Quick Start 
ImReP is a method for rapid and accurate profiling of the adaptive immune repertoires from regular RNA-Seq data
 
Download ImReP using 
```
git clone https://github.com/mandricigor/imrep.git
```

Install ImReP from the base directory

```
cd imrep
./install.sh 
```

Run ImReP analysis by a single command for the BAM file with mapped and unmapped reads (preferred). BAM file needs to be indexed (.bai file)

```
./imrep-bam.sh reads.bam
```

Find ImReP analysis in `reads` directory. Learn more about ImReP output  [here](https://github.com/smangul1/rop/wiki/ROP-output-details) 


# ImReP Tutorial

Use the sidebar on the right to navigate ImReP tutorial. 


# What is ImReP
ImReP is a computational tool to assemble CDR3 sequences from RNA-Seq reads and provide immune repertoire as a set of clonotypes with the corresponding counts. 

We assume you have a basic knowledge of sequence analysis and of Unix-based operating systems (although you should be able to run the pipeline on MacOS, some commands may require modification). If you have limited knowledge of UNIX, we encourage you to follow the [Unix Tutorial](https://github.com/smangul1/rop/wiki/UNIX-Tutorial). 

In this tutorial we provide instructions on how to install and run the tool, as well how to interpret and use its output. 
* [[Installation instructions|installation-instructions]]
* [[Running ImReP|running-imrep]]
* [[ImReP input|imrep-input]]
* [[Examples|examples]]
* [[ImReP output|imrep-output]]
* [[Example of running ImReP|Example-of-running-ImReP]]
* [[Run ImReP for bams (with mapped and unmapped reads) **(NEW)**|Run-ImReP-for-bams-(with--mapped-and-unmapped-reads)]]

Please do not hesitate to contact us (imandric1@student.gsu.edu, smangul@ucla.edu) if you have any comments, suggestions, or clarification requests regarding the tutorial or if you would like to contribute to this resource.
