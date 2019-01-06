# Goals
1. A description of your assembly and FASTA file with the result.

2. A comparison of the CHS genes from P. andina with the corresponding genes in P. infestans (and if you are interested, some other oomycetes).

3. A comparison of the largest contigs in your assembly with the corresponding parts of the P. infestans genome which was published in 2009 [1]. 

4. There P. andina genome has already been shown to be a hybrid of P. infestans and some other unknown Phytophtora [2]. Can you determine whether this hybrid actually would contribute information to Stefan Klinter’s study?

# 2018.11.29
__Tasks__ 

1. How to perform genome assembly in an unknown species?
2. How to compare the de novo assembly with other assemblies
3. Using blast to find the other species in hybridization

__Resources__

1. De novo assembly validation tutorial in Scilife 
2. Data source: https://gold.jgi.doe.gov/project?id=8434
3. Biostar handbook

__Tools__ 

De Bruijn Assemblers: Trinity, forge, abyss, velvet
recommended by Illumina

__When git committing, specify the git branch__

# 2018.11.30
__Presentation Notes__

1. BLAST will help when scaffolding doesn't work.
2. __Assembly tools__:
   ABySS, Velvet SPAdes assembler: De Bruijn model; 
   SGA: OLC
3. __Alignment tools__:
   BLAST, Mummy
4. __Assessment tools__:
   BUSCO

# 2018.12.02

__LITERATURE__

__Assembly tutorial: Biostar handbook__

The _white whale_ of assembly: Obtaining a single linear genome. However, this is not possible because of the large-scale genomic variation.

Different assemblers are designed for different data. Illumina-based assembler requires shorter read lengths. PacBio-based assemblers should deal with the high error rates.

### Step 1: Data Overview
1. What kind of systematic errors in the sequencing and the error rate.
2. Read length, including median, distribution, maximum.
3. Do I need to deal with the diploid condition
4. What's the estimated size of the genome?
5. What's the estimated sequencing coverage
6. Is there paired-end in the dataset? If yes, what's the insert size?
7. Will there be repetitive regions? How much repetition and where are they
### Step2: Quality Control
Based on FastQC
### Step3: Assembling, scaffolding, and bridging
### Step4: Assemble quantity evaluation
1. contiguity: Producing the longest contigs. e.g. N50
2. correctness: assembling contigs with fewer errors.
3. completeness: cover the entire original sequence and minimize missing regions.
__I would rather have longer contigs instead of having high accuracy because of the lack of genome info.
__N50__ is a good way to evaluate. However, it rewards misjoining. 
### Step5: Adjusting parameters
The assemblers are very sensitive to parameters.
There are many parameters in Trinity to choose from. For example, _k-mer_ from 30bp to 100bp.
Increasing the k-mer size will lead to a decrease of identical k-mers. A long k-mer will contains more error.
__In general, you should use the largest k-mer size possible__
### Step6: Visualization
IGV, coverage

__Phytophthora emergency paper__

1. One mechanism of emergence of plant pathogens is the hybridization between individuals of different species or subspecies, which may allow rapid evolution and adaptation to new hosts or environments.
2. P._andina_ isolates have one allele derived from a P.infestans parent and a second divergent allele from the unknown species belonging to the _Phytophthora_ clade 1c.
3. Some close relatives: P.mirabilis, P.ipomoeae.
4. Important genes in identification: ypt1, trp1, btub, PiTG11126
5. __P._infestans_ genome is large(240Mb), highly repetitive(~74%) and identical or nearly identical with P._andina_ in ITS sequences.__
6. The Andes are a hotspot of Phytophthora diversification.

__P.infestans genome paper__
 
__Nice Paper!__
![genome assembly statistics](https://media.nature.com/full/nature-assets/nature/journal/v461/n7262/images/nature08358-t1.jpg)
## INPUT DATA DESCRIPTION
## SRR1817238
file size = 4.1Gb

#spots = 44.4M

#bases = 6.7Gbp

#size = 4.4G

#Reads = 44445500  `zcat SRR.fastq.gz | wc -l` , devided by 4

GC content: 49.5%

Format: 
Illumina fastq four line

Preprocess:
1. Low-quality bases and residual adapter sequence were trimmed from the 3' end of DNA reads with a mismatch rate of 0.333
2. Paired reads overlapping by at least 11bp were collapsed into a single read with a recalibrated base quality.
3. Reads shorter than 25bp are removed.

__I am not going to perform quality control of the reads data since the data is preprocessed already.__

> __zcat + pipeline__ exploring large file without complete decompressing.

__SOFTWARE__
> module add bioinfo-tools
>
> module avail
>
> trinity/2.8.2

# 2018.12.03
Trinity is a transcriptome assembler. Lars recommended __SGA__ as an alternative assembler.
> module add bioinfo-tools
>
> module avail
>
>'SGA/0.10.14'

SGA is a __de novo__ genome assembler based on the concept of __string graphs__. The major goal of SGA is to be very __memory efficient__, which is achieved by using a compressed representation of DNA sequence reads.
__Readings__
1. [The SGA assembler](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3290790/) 
2. [SGA example](https://github.com/jts/sga/tree/master/src/examples) 
3. [assembly tutorial overall](https://bioinformaticsdotca.github.io/BiCG_2017_mod3_assembly)

# 2018.12.04
__STEP1: SGA preprocess__

Prepare reads for assembly. It can perform optional quality filtering/trimming. By default
it will discard reads that have uncalled bases ('N' or '.'). It is mandatory to run this command on real data. 
>sga preprocess -o SRRxxx.pre.fastq.gz SRRxxx.fastq.gz

# 2018.12.05
    #!/bin/bash
    CPU=16
Maybe I can try more CPUs

    # correction k mer
    CK=30
    # require at least N kmer coverage for each kmer in a read
    COV_FILTER=4
    # overlap parameter for final assembly
    OL=75
    # max gap difference
    MAX_GAP_DIFF=1
    # Overlap size
    MOL=55

I copied these parameters from the sga example script directly. __Will adjust them after getting primary results.__

    # Parameter for the small repeat resolution algorithm
    R=10

In the example, they said this is the only parameter. __I Don't understand__

__preprocess__

    sga preprocess -o SRR1817238.pre.fastq /proj/uppstore2018202/fuqi/SRR1817238.fastq
    echo "preprocess done"

44398572 reads out of 44445500 reads are kept. 99.89%

68 reads failed primer screening

### Indexing

    # indexing done
    sga index -t 16 --no-reverse SRR1817238.pre.fastq
    echo " indexing done"

### Error correction

    # perform error correction with k-mer 
    sga correct -k $CK --discard --learn -t $CPU -o reads.errorCorrection.k$CK.fastq SRR1817238.pre.fastq
    echo "sga correction done" 

Output: k-mer coverage histogram __needs further interpretation__

One step is run-length burrows-wheeler transform: __For compression?__

parameters in error correction:

min count max base = 4

base threshold = 2

count offset = 1

__No idea what they are__

### Index corrected data
    sga index -t $CPU reads.errorCorrection.k$CK.fastq
    echo "sga index corrected data done"

__VERY STRANGE OUTPUT__
  
    @SRR1817238.23426338 in reads.errorCorrection.k30.fastq contains non-ATGC characters.

![strange read file](https://github.com/FuqiXu/BB2289/blob/master/Screenshot_2018-12-06_00-12-43.png)

__I am considering discarding this read.__

__Skype with Lars__

1. k-mers that have tried: 64bp to 160bp
2. Phylogenic analysis might be helpful in the gene and species identification stage.

# 2018.12.07
### kmer coverage histogram, output of the sequencing error correction
![kmer coverage histogram](https://github.com/FuqiXu/images/blob/master/kmer%20coverage%20histogran.png)

It shows how often a kmer appears in the reads database. For example, coverage 9, counts 24000, means there are 24000 kmers that appear nine times in the whole dataset. The high count number in coverage one indicates that there are many kmers that only appeared once. It might because of sequencing errors. As for the kmers with coverage higher than 73, it indicates there are many repetitive areas, which agrees with the description of _P.infestan_ genome. In _P.infestan_genenome_, there are around 74% repetitive regions.

From the image, we can conclude that __our genome is 9X genome__

### File corruption problem
Solved by rerun.

# 2018.12.12
Compute the structure of the string graph

`    $SGA_BIN overlap -m $MOL -t $CPU merged.k$CK.rmdup.fa`

    `string graph structure computation done`

Perform the contig assembly without bubble popping

`    $SGA_BIN assemble -m $OL -g $MAX_GAP_DIFF -r $R -o assemble.m$OL merged.k$CK.rmdup.asqg.gz`

    `Error: Unknown ASQG file record tag: >m^K¢ü^?`

__This error is annoying! I tried to rerun it from the start many times, still can't solve it.__

# 2018.12.15
I can't solve the interupped data problem. So I re downloaded the data and run everything again. Last time, I used _wget_ for downloading from NCBI. It is slightly different with the data stored in uppmax.This time I download the fastq file with:

    module add sratools/2.9.1-1
    fastq-dump -F SRR1817238
# 2018.12.16
After getting new dataset, re-run the program, checking the script, I still come across interupptions in SGA. And I can't find a solution in google. __ I give up :sob::sob::sob:


# 2018.12.17
I switched to __SKESA__

"SKESA is a DeBruijn graph-based de-novo assembler designed for assembling reads of microbial genomes sequenced using Illumina. Comparison with SPAdes and MegaHit shows that SKESA produces assemblies that have high sequence quality and contiguity, handles low-level contamination in reads, is fast, and produces an identical assembly for the same input when assembled multiple times with the same or different compute resources. SKESA has been used for assembling over 272,000 read sets in the Sequence Read Archive at NCBI and for real-time pathogen detection."

> module add gcc >4.9
>
> module add SKESA
>
> #kmer size
>
> CK=31
>
> skesa --cores 50 --memory 200 --fastq SRR18178238.fastq --contigs_out skesa_k$CK.out --kmer $CK

__It helps a lot to try run the script locally before submitting the script to the cluster.__ It's so disappointing to queue for six hours and find out you add a wrong space in the code. 

__Features of SKESA__

1. It only takes odd number of kmer size
2. Uses a lot of memory (>100GB) and high CPU cost
3. Fast

# 2018.12.18
### Assembly quality assessment
__QUAST__ is "a quality assessment tool for evaluating and comparing genome assemblies. This tool improves on leading assembly comparison software with new ideas and quality metrics. QUAST can evaluate assemblies both with a reference genome, as well as without a reference. QUAST produces many reports, summary tables and plots to help scientists in their research and in their publications. In this study, we used QUAST to compare several genome assemblers on three datasets. "

After tryed kmer 31,41,51,61,71,81,91 in SKESA. I used QUAST to evaluate these seven assemblies in my own comupter.

> ./quast.py /home/fuqi/Documents/BB2491_HighThroughputAnalysis/project/skesa_* -o /home/fuqi/Documents/BB2491_HighThroughputAnalysis/project

QUAST is very fast!

![QUAST cumulative length](https://github.com/FuqiXu/images/blob/master/cumulative%20length.png)

![QUAST statistics summary](https://github.com/FuqiXu/images/blob/master/statistics.png)

Based on this table, __kmer = 41 is the best parameter__, although the N50 is not the biggest.

# 2019.01.02
We compared different assembly results and selected the best assemble result for further analysis.
Maria's assemble with kmer 30 returns the best result.

||Assembler|BestKmer|N50|
|--|--:|--:|--:|
|Maria|Abyss|20|1204 |
|Fuqi|skesa|31|901|

### Description of Abyss_k30.fa
> python2 quast.py abyss_k30.fa 

Number of contigs:28029 

Largest Contig: 9512 

N50: 1204

![Abyss Kmer30](https://github.com/FuqiXu/images/blob/master/Abyss_k30_overview.png)

### Abyss Assembler
A de novo sequence assembler intended for short paired-end reads and large genomes.

"A common shortcoming of the available tools is their inability to efficiently assemble vast amounts of data generated from large-scale sequencing projects, such as the sequencing of individual human genomes to catalog natural genetic variation. To address this limitation, we developed ABySS (Assembly By Short Sequences), a parallelized sequence assembler. "

# 2019.01.03
### Gene Prediction with QUAST
"A comparison of the CHS genes from P. andina with the corresponding genes in P. infestans (and if you are interested, some other oomycetes)"

### 1. Download P.infestans genome
[GCF_000142945.1_ASM14294v1_genomic.fna](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/142/945/GCF_000142945.1_ASM14294v1/GCF_000142945.1_ASM14294v1_genomic.fna.gz)

[P.infestans genome annotation](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/142/945/GCF_000142945.1_ASM14294v1/GCF_000142945.1_ASM14294v1_genomic.gbff.gz)
 
 median total length (Mb): 190.329

 median protein count: 17797

 median GC%: 36.9

### 2. Run Quast

There are two gene prediction methods in QUAST/5.0.4,

1) GeneMark-ES

2) Glimmer

__Gene prediction with quast takes a lot of memory__

Quast in uppmax is version 4.5.4, not the latest one. --fungus tag not available.

> module add quast
>
> cd ~/Assembly/project
>
> quast.py data/Abyss_k30.fa -o genePrid/ -R ref/GCF_000142945.1_ASM14294v1_genomic.fna -G ref/GCF_000142945.1_ASM14294v1_genomic.gbff --gene-finding

__Gene prediction failed.__ No clear error report. Might because GeneMark.hmm license expired.

### 3. Get CHS gene

No known CHS genes in P.infestans. Searched other oomycetes instead.

Gene1 ID: 20654271 Species: Phytophthora sojae (strain: P6497) [Fasta](https://www.ncbi.nlm.nih.gov/nuccore/NW_009258115.1?report=fasta&from=13072059&to=13073114&strand=true)

Gene2 ID: 20641245 Species: Phytophthora sojae (strain: P6497) [Fasta](https://www.ncbi.nlm.nih.gov/nuccore/NW_009258115.1?report=fasta&from=12997592&to=12998567&strand=true)

# 2019.01.06
Just realized we had a chs.fa file provided already.[chs.fa](https://github.com/FuqiXu/images/blob/master/chs.fa)

1. Remember to __go through the original files__ to save more time. 
2. __Backup__ the raw data when starting the project! 
3. __Don't save anything important in a shared folder__. Other people might move or delete it!

### Description of CHS

11 sequences. __4 species__: P.sojae(2),P.ramorum(2), P.infestans(1), S.parasitica(6)

__CHS gene__

"Chalcone synthase or naringenin-chalcone synthase (CHS) is an enzyme ubiquitous to higher plants and belongs to a family of polyketide synthase enzymes (PKS) known as type III PKS. Type III PKSs are associated with the production of chalcones, a class of organic compounds found mainly in plants as _natural defense mechanisms_ and as _synthetic intermediates_. CHS was the first type III PKS to be discovered.[1] It is the first committed enzyme in flavonoid biosynthesis.[2] The enzyme catalyzes the conversion of 4-coumaroyl-CoA and malonyl-CoA to naringenin chalcone."

### BLAST, searching for CHS genes in P.andina
_Not responding with the online tool, try BLAST on UPPMAX_

_ref: Biostar handbook April 2017_


> module add bioinfo-tools
>
> module add blast/2.7.1
> 
> #Run blast indexer
>
> makeblastdb -in Abyss_k30.fa -dbtype nucl -out Abyss_k30
> 
> tblastn -db Abyss_k30 -query chs.fa -outfmt 7

Output:grinning::relieved:

[chs.fa against P.andina_Abyss_assembly](https://github.com/FuqiXu/images/blob/master/blast_chs_andina.out)

All eleven CHS genes returns are found in the Abyss assembly file. I used __E-value__ > __bitscore__ > __% identity__ > __alignemnt length__, three parameters to evaluate the output and three best matches are found:

|Species|query|e-value|% identity|alignment length|bit score|
|-|-|-|-|-|-|
|P.sojae|chs_Psoj1|0|92.696|575|fsdf|
|P.ramorum|chs_Pram1|0|93.728|574|df|
|P.infestan|chs_Pinf|0|99.831|591|1205|

The best alignment of P.andina is chs_Pinfestan.

![P.andina assembly](https://github.com/FuqiXu/images/blob/master/blast_chs_andina.png)

[chs.fa against P.infestans genome_WGS](https://github.com/FuqiXu/images/blob/master/blast_chs_infestans.out)

### ? What's the point of blasting P.infestans genome?

![P.infestans](https://github.com/FuqiXu/images/blob/master/blast_chs_infestans.png)

#### Tips: Avoid long waiting time on uppmax 
:tada::tada::tada: Finally figure out why it takes forever to queue.

sbatch -n : Request that a minimum of minnodes nodes be allocated to this job._If a job's node limits are outside of the range permitted for its associated partition, the job will be left in a PENDING state. This permits possible execution at a later time, when the partition limit is changed_

### Best Alignment of CHS gene
> tlastn -query your.fa -db your_db.fa -outfmt 0 -out best_blast.out

[best hit fasta](https://github.com/FuqiXu/images/blob/master/best_hit.fasta)

![best query description](https://github.com/FuqiXu/images/blob/master/best_query%20description.png)

The CHS gene in P.andina assembly aligns with the P.infestans CHS gene perfectly, with only one mismatch at the end of the sequence.

![best alignment](https://github.com/FuqiXu/images/blob/master/best_alignment.png)

__We split the work and now I have finished my part!!!__

![Cheers](https://github.com/FuqiXu/images/blob/master/woohoo.gif)