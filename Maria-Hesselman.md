# Project Diary for Assembling *Phytophthora andina*
## Maria Hesselman

**This is the project diary of Maria Hesselman for the course Analysis of data from high-throughput molecular biology experiments at KTH.** 

## Wednesday November 28, 2018
### Project start: 

During this project, we aim to assemble the genome of the oomycete *Phytophthora andina* (*P. andina*) and analyse its chitin synthase genes. 

We were provided with a dataset containing Illumina reads of the *P. andina* genome. This file contains 44 445 500 reads. 

## Friday November 30, 2018
### Trying out abyss

We decided that each member of our group is going to try one assembler and then we will compare the produced contains. Today, I am trying out abyss and looking up the different parameters. 

Abyss: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2694472/ 

## Saturday December 1, 2018
### First test assembly done with Abyss

Today I looked at the results from a first test assembly that I ran using the command:

`abyss-pe k=64 name=first_assembly se=/home/mches/P_andina/data/Phytophthora_andina/SRR1817238.fastq`

I did not put much thought into the chosen k-mer size because I just wanted to make sure that the assembly would work. 

The resulting contigs have the following statistics:

`n       n:500   L50     min     N80     N50     N20     E-size  max     sum     name`

`2660545 51674   19380   500     571     724     1028    832     3788    38.2e6  first_assembly-unitigs.fa`

The next step is to read literature and find out what a suitable k-mer size is for our data as well as other parameters that can be tweaked. 
![](~/Downloads/R1D.jpg)