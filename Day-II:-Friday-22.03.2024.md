# Part 1: Working with Docker images

Example commands and materials are available [here](https://training.nextflow.io/basic_training/containers/).


# Part 2: Querying genome metadata and sequencing projects using GoaT

# Part 3: Sequencing reads pre-processing and quality control
> **Exercise:** Check the mini-ONT output directory structure and run's report. Let's see if you can use your CL skills to navigate through the output directory, check data size, and final merge sequencing raw reads.
  


## Quality Control: execution time 

Assess the quality of the raw nanopore reads using tools like FastQC or NanoPlot to identify any issues needing attention.


> **Exercise:** Remember the mamba environment `qc_env` that we created yesterday, activate it.

- Use fastqc program to test the quality of the sequencing read.

````bash
fastqc -i [raw_reads].fastq.gz
````
- Another tool is [NanoPlot](https://github.com/wdecoster/NanoPlot)

The generated plot is not very informative to me, what do you think?

````bash
NanoPlot -t 2 --fastq [raw_reads].fastq.gz --maxlength 40000 --plots dot --legacy hex
````

## Adapter Removal using PoreChop:

````bash
porechop –-input reads.fastq -o reads_porechopped.fastq --discard_middle
````

> **Exercise:** Check the read quality after adapter removal. do you notice differences?


# Workflow management with Nextflow

# Introduction to nf-core