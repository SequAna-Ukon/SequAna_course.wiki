# Part 1: Working with Docker images

Example commands and materials are available [here](https://training.nextflow.io/basic_training/containers/).


# Part 2: Querying genome metadata and sequencing projects using GoaT

# Part 3: Sequencing reads pre-processing and quality control
> **Exercise:** Check the mini-ONT output directory structure and run's report. Let's see if you'd be able to use your CL skills to navigate through the output directory, check data size, and final merge sequencing raw reads.

> **Exercise:** Remember the mamba environment `qc_env` that we created yesterday, activate it.

- from now on, i will adopt the strategy of "one environment per step", you are supposed to:
    - create your directory.
    - create your environment of each step using the packages list file ```conda_packages.txt``` which is placed in the ```Results``` directory. 
      You can install the list of packages using:
      ````bash
       mamba install --file conda_packages.txt
      ````
    - i palced the pre-produced results for each step to save time.  
 

> **Exercise:** Check the number of the raw reads 

- as we dealing with very high number of reads, then i subset ```22``` of reads to run the analysis over it while the pre-produced results are based on the full set of data

## Quality Control: 

Assess the quality of the raw nanopore reads using tools like FastQC or NanoPlot to identify any issues needing attention.

- We will Use [NanoPlot](https://github.com/wdecoster/NanoPlot) to test the quality of the sequencing read. 

(execution time: 25m47,291s ) 

````bash
NanoPlot -t 10 --fastq [raw_reads].fastq.gz --maxlength 40000 --plots dot --legacy hex -o nanoplot
````
> **Exercise:** Check out some of the .png plots and the contents of ```NanoStats.txt```. Also, download ```NanoPlot-report.html``` for both files to your local computer and answer the following questions:

A. How many reads are in the files?
B. What are the average read lengths? What does this tell us about the quality?
C. What is the average base quality and what kind of accuracy do we expect?

> **Hint:** error probability (p) =10^(−Q/10) ×100%
  Where: Q is the Quality Value.


## Adapter Removal using PoreChop: 

(execution time: 156m30,495s)
````bash
porechop -i [raw_reads].fastq.gz -o [clean_reads].fq -t 10 --discard_middle

gzip [clean_reads].fq
````

> **Exercise:** Check the read quality after adapter removal and download the html files from the server. do you notice differences?


# Workflow management with Nextflow and introduction to nf-core

Chris Hakkaart will run his training based on [THIS](https://training.nextflow.io/) training