# Part 1: Working with Docker images

Example commands and materials are available [here](https://training.nextflow.io/basic_training/containers/).


# Part 2: Querying genome metadata and sequencing projects using GoaT

# Part 3: Sequencing reads pre-processing and quality control
> **Exercise:** Check the mini-ONT output directory structure and run's report. Let's see if you'd be able to use your CL skills to navigate through the output directory, check data size, and final merge sequencing raw reads.

> **Exercise:** Remember the mamba environment `qc_env` that we created yesterday, activate it.

- from now on, i will adapt the strategy of "one enviroment per step", you suppose to:
    - create your own directory.
    - create your eviroment of each step using the packages list file ```conda_packages.txt``` which placed in the ```Results``` directory. 
      You can install the list of packages using:
      ````bash
       mamba install --file conda_packages.txt
      ````
    - i palced the pre-produced results for each step to save time.  
 

> **Exercise:** Check the number of the raw reads 

- as we dealing with very high number of reads, then i subset ```22``` of reads to run the analysis over it while the pre-produced results are based on the full set of data

## Quality Control: 

Assess the quality of the raw nanopore reads using tools like FastQC or NanoPlot to identify any issues needing attention.



- Use fastqc program to test the quality of the sequencing read. 

(execution time )
````bash
fastqc [raw_reads].fastq.gz -t 10 -o qc_before/
````
- Another tool is [NanoPlot](https://github.com/wdecoster/NanoPlot) 

    - The generated plot is not very informative to me, what do you think?

(execution time: 25m47,291s ) 
````bash
NanoPlot -t 10 --fastq [raw_reads].fastq.gz --maxlength 40000 --plots dot --legacy hex -o nanoplot
````

## Adapter Removal using PoreChop: 

(execution time )
````bash
porechop –-input reads.fastq -o reads_porechopped.fastq --discard_middle
porechop -i [raw_reads].fastq.gz -o [clean_reads].fq.gz -t 10 --discard_middle
````

> **Exercise:** download the html files from the server and Check the read quality after adapter removal. do you notice differences?


# Workflow management with Nextflow

# Introduction to nf-core