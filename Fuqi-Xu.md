# 2018.11.29
## Project meeting
### Tasks 
1. How to perform genome assembly in an unknown species?
2. How to compare the de novo assembly with other assemblies
3. Using blast to find the other species in hybridization
### Resources:
1. De novo assembly validation tutorial in Scilife 
2. Data source: https://gold.jgi.doe.gov/project?id=8434
3. Biostar handbook
### Tools: 
De Bruijn Assemblers: Trinity, forge, abyss, velvet
recommended by Illumina

__When git committing, specify the git branch__

# 2018.11.30
## Presentation Notes
1. BLAST will help when scaffolding doesn't work.
2. __Assembly tools__:
   ABySS, Velvet SPAdes assembler: De Bruijn model; 
   SGA: OLC
3. __Alignment tools__:
   BLAST, Mummy
4. __Assessment tools__:
   BUSCO

# 2018.12.02
## Assembly tutorial: Biostar handbook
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
__I would rather have longer contigs instead of having high accuracy because of the lack of genome info. __
__N50__ is a good way to evaluate. However, it rewards misjoining. 
### Step5: Adjusting parameters
The assemblers are very sensitive to parameters.
There are many parameters in Trinity to choose from. For example, _k-mer_ from 30bp to 100bp.
Increasing the k-mer size will lead to a decrease of identical k-mers. A long k-mer will contains more error.
__In general, you should use the largest k-mer size possible__
### Step6: Visualization
IGV, coverage





