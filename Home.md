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

ImReP is a method to quantify individual immune response based on a recombination landscape of genes encoding B and T cell receptors (BCR and TCR).  ImReP is able to efficiently extract TCR and BCR reads from the RNA-Seq data and assemble clonotypes (defined as clones with identical CDR3 amino acid sequences)  and detect corresponding V(D)J recombinations. Using CAST clustering technique, ImReP is able to correct assembled clonotypes for PCR and sequencing errors.

# Preprint

Mangul, Serghei, et al. ["Profiling adaptive immune repertoires across multiple human tissues by RNA Sequencing"](http://www.biorxiv.org/content/early/2017/03/25/089235) bioRxiv (2016): 089235. 

# Presentations

Slides from my talk at PSB 2017 workshop on Open Data for Discovery Science are available [here](https://sergheimangul.files.wordpress.com/2017/01/psb2017_public1.pdf)

# Contact 

This software was developed by [Igor Mandric](https://github.com/mandricigor) and [Serghei Mangul](https://sergheimangul.wordpress.com/). Please do not hesitate to contact us (mandric.igor@gmail.com, smangul@ucla.edu) if you have any comments, suggestions, or clarification requests regarding the tutorial or if you would like to contribute to this resource.