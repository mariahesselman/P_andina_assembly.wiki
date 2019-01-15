
# Project title: Assembling Phytophthora andina
**Date:29/11/2018**
### **Research question: Identify unknown Phytophthora and determine whether P.andina is good option to study CHS genes.**
### **Learning objectives:**
* Perform genome assembly of short reads from Illumina and learn to validate assembly
* Learn the tricks of the trade to be an efficient computational biologist
[How to be a computational biologist](https://www.nature.com/articles/nbt.2740)
### **Goals:**
* Perform genome assembly of P.andina using software tools recommended by Illumina
* Validate assembly
* Choose the best assembly 
* Compare CHS genes from P.andina with genes from P.infestans 
* Identify unknown Phytophthora
### **Assemblers:Abyss,Forge,Trinity and Velvet**
**Date: 30/11/2018**
* How to organize this project? 
[A Quick Guide to Organizing Computational Biology Projects](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000424)
* Read manual on velvet assembler
* Should we use fastqc on the fastq file? Even when the data has  been assembled before and we 
  are not dealing with raw reads?
* Perform genome assembly with velvet 
* Try genome assembly with kmer=29 and then use velvet optimiser to get the best kmer
* Should fastqc be used on SAM file after assembly?
* How to validate assembly? Read about ways to do it. What is the best way to validate? Use 
  BUSCO?REAPR?
* Details on data:
[SRR1817238 ](https://www.ncbi.nlm.nih.gov/sra/?term=SRR1817238)
1. Short reads
2. Sequenced using Illumina Hiseq 2000
3. PALEOMIX pipeline was used for preprocessing
[PALEOMIX documentation](https://media.readthedocs.org/pdf/paleomix/latest/paleomix.pdf)
4.Paired reads overlapping by 11bp were collapsed into single reads using PALEOMIX with re- 
  caliberated base quality

**Date: 4/12/2018**
* **Problem:**Velvet could not generate index files due segmentation fault 
* Genome assembly could not be generated
* **Solution:**Use SPAdes or put data in velvet software folder

**Date: 7/12/2018** 
* Tried spades instead of velvet, got an assembly but with an error message saying that the job was finished abnormally
* Default kmer values were used with spades initially
* Memory issues were experienced.
* Find a way to get N50 value from spades output
*  Bandage can be used to look at contigs.
* Try velvet again with 30 as kmer value
* Set path of output directory from velvet to uppstore


**Date: 14/12/2018**
* Managed to run velvet assembler on dataset with Kmer value 30
* Ran sbatch script to execute VelvetOptimizer on dataset to find the optimum Kmer value.
* Program will try Kmer values from 31 to 40 on dataset
* Based on results try different range of values
* Had a meeting with project group to divide up tasks
* Attended lecture on poster presentation
* Read paper on poster presentation

**Date: 13/1/2019**
* Tried a batch script which would take different kmer values to produce different assemblies with velvet. 
  However, velvet only managed to produce index files with different kmer values and not assemblies. This might be 
  because of memory issues instead of problems with the actual bash script.
![](https://user-images.githubusercontent.com/36620060/51159304-c61e3c80-1888-11e9-81d6-788e67f93ee6.png)
* Velvet worked with kmer 30 but failed to work from kmer 40
![](https://user-images.githubusercontent.com/36620060/51159301-c0285b80-1888-11e9-97e3-177bff1d105d.png)
* Continued to work with SPAdes instead of working with velvet.
![](https://user-images.githubusercontent.com/36620060/51160099-b56fc580-188c-11e9-88ac-3bbaf5e614ae.png)
* Spades assembly with kmer value 61 was obtained as the best assembly.
* Quality of the assemblies were assessed using QUAST.
![](https://user-images.githubusercontent.com/36620060/51160504-89554400-188e-11e9-99c2-91d6bf87935d.png)
![](https://user-images.githubusercontent.com/36620060/51083332-cb5c7980-1718-11e9-9b27-8144e1ee2d84.png)
![](https://user-images.githubusercontent.com/36620060/51083333-cf889700-1718-11e9-86a9-5adb916ad84a.png)
**Date: 14/1/2019**
* Tried to align assembly obtained using Abyss with P.infestans genome
* Mummer, blat and blast were a few good options
* Tried mummer on galaxy but could not obtain any result even after running mummer overnight.
* Blast was chosen instead of blat because blast is more sensitive.
* Created a database with P.infestans genome using makeblastdb
![](https://user-images.githubusercontent.com/36620060/51160343-d389f580-188d-11e9-9266-d6949cbcf830.png)
* used blastn to align assembly(all contigs) obtained using Abyss(kmer = 30) to P.infestans genome
![](https://user-images.githubusercontent.com/36620060/51160155-fb2c8e00-188c-11e9-872e-7c9e6be50346.png)
*  Obtained a very large alignment out file



 






 
