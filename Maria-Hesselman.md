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

N50 = 724

The next step is to read literature and find out what a suitable k-mer size is for our data as well as other parameters that can be tweaked. 


## Thursday December 6, 2018
### Finding a better k-mer size

The previous time I ran the assembly, I used a k-mer size of 64. To see if I get a better N50 score when changing the k-mer size, I re-ran the assembly with a k-mer size of 90 and 50. The maximum k-mer value for Abyss is 96. 

While this is running, I am reading about the genome of *P. infestans*, one of the species which *P. andina* is a hybrid of. According to some, *P. infestans* originated in the Toluca valley of Mexico, which is where I am from. That was very interesting. 

The assembly with a k-mer size of 90 had a lower N50 score than the one with k-mer size 64.

N50 = 873 (k-mer size 50)

N50 = 724 (k-mer size 64)

N50 = 694 (k-mer size 90)



*References* 

[Genome sequence and analysis of the Irish potato famine pathogen Phytophthora infestans (Haas et al., 2009)](https://www-nature-com.focus.lib.kth.se/articles/nature08358)

[Genomic Characterization of a South American Phytophthora Hybrid Mandates Reassessment of the Geographic Origins of Phytophthora infestans (Martin et al. 2015)](https://academic.oup.com/mbe/article/33/2/478/2579558)

## Friday December 14, 2018
### Project planning

We decided to run our respective assemblers with k-mer sizes between 30 and 90 with 10 step intervals. We then divided up the tasks that we will do once we find the best assembly. I will evaluate our assembly by comparing it to other Phythopthora species reference genomes and seeing how many genes we managed to cover in our assembly. 

## Monday December 17, 2018
### K-mer test

I ran the assembler abyss with the k+mer sizes we decided to try. 

## Wednesday December 19, 2018
### Visualising results

I made a mistake in the bash script used for testing the k-mer sizes and the resulting files were put in my home directory exhausting the memory. So the assembler was only run on k-mer sizes: 30, 40, 50, and 90. 

![](https://github.com/mariahesselman/images/blob/master/Picture1.png)

I am now running it on missing k-mer sizes: 60, 70 and 80. I will add these results to the above figure hopefully tomorrow. I am working from Colorado now with very limited internet access. 

## Thursday December 20, 2018
### Missing k-mer sizes added and assembly stats

![](https://github.com/mariahesselman/images/blob/master/Picture2.png)

I will try to evaluate the assemblies using QUAST.

"QUAST stands for QUality ASsessment Tool. The tool evaluates genome assemblies by computing various metrics."

[QUAST manual](http://quast.bioinf.spbau.ru/manual.html#sec1)

`wget https://downloads.sourceforge.net/project/quast/quast-5.0.2.tar.gz`

`tar -xzf quast-5.0.2.tar.gz`

`chmod +x ./quast-5.0.2/quast.py`

`./quast-5.0.2/quast.py ./fasta_files/k_*-3.fa -o ./`


Using QUAST to evaluate the 7 assemblies, I can see that a k-mer size of 30 produces the best assembly.

![](https://github.com/mariahesselman/images/blob/master/Screenshot%202018-12-20%20at%2021.14.19.png)

K-mer size 30 also has the best Nx scores of all assemblies:

![](https://github.com/mariahesselman/images/blob/master/Nx_plot.png)

![](https://github.com/mariahesselman/images/blob/master/cumulative_plot.png)

QUAST can also be used for gene predictions with or without a reference meaning that it will be a useful tool for the next steps in the project. 

### Using QUAST with reference genome

I downloaded the *P. infestans* reference genome from:

[P. infestans reference genome](https://www.ebi.ac.uk/ena/data/view/GCA_000142945.1)

I will now play around a bit with QUAST and see how I can use the reference genome to assess the assembly that got the best statistics in the previous step. 

## Friday January 4, 2019
### Using QUAST and ICARUS to compare the largest contigs in the assembly to the P. infestans genome


I ran QUAST with the *P. infestans* genome as reference with the following command:

`./quast-5.0.2/quast.py -o ./largest_contigs/ -r ./fasta_files/AATU01.fasta --eukaryote --large --glimmer ./fasta_files/k_30-3.fa`

However, the contig alignment viewer was not produced which is what I am interested in. I have to compile all of the sub-parts of QUAST. 

After manually compiling QUAST again, I am still not getting the contig alignment viewer file to be seen in icarus. I think a better option will be to use Mummer software.

I ran the nucmer function in the mummer package that aligns my contigs to a reference genome. This went very smoothly. However, the function to turn the .delta file into a PNG plot took longer than I queued the script for.

## Saturday January 5, 2019
### Failed mummer plot trying again

The plotting of the coordinates file generated by MUMmer failed due to time limit on Uppmax. I now queued it again for 15 hours hoping that this will be enough. 

## Sunday January 6, 2019
### Failed mummer plot...AGAIN

15 hours were not enough to generate the plot. This seems fishy and I don't understand why this would take so much time. I am giving up on Mummer for now and trying BLAST.

## Monday January 7, 2019
### Preparations for poster

We have now divided up the tasks for the poster.
Since I could not get QUAST or Mummer to work for the comparison of our contigs to the infestans genome, I have taken on some other tasks. Aishu ran BLAST using the abyss assembly against the infestans genome to compare our contigs to that genome.

Tasks today:

1. I will produce a figure comparing the best assemblies from the four different assemblers that we tried: Megahit, skesa, spades, and abyss. For this I will use QUAST.

`./quast-5.0.2/quast.py ./fasta_files/*.fa -o ./best_assemblies_quast_results`

2. I will analyse the BLAST results from searching our best assembly against the infestans genome.

I couldn't make sense of the BLAST output that I got from my teammate so I decided to re-do the blast search using only the longest contigs of our assembly. For this I wrote a fasta parser in Python that extracts contigs longer than 3000 bases from our assembly. There are 94 contigs longer than 3000 bases.

My parser is available here: [Fasta parser](https://github.com/mariahesselman/P_andina_assembly/blob/Maria/scripts/fasta_parser.py)

I will now blast these 94 contigs against the P. infestans genome.

`makeblastdb -in /home/mches/P_andina/data/Phytophthora_andina/AATU01.fasta -dbtype nucl -out infestans_db 

blastn -db infestans_db -query /proj/uppstore2018202/mches/long_contigs.fa -out blast_result -max_hsps 1` 

3. I will produce a figure showing some stats about our best assembly.

4. I will put our findings into a biological context. 

