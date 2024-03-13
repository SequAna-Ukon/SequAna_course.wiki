# Part 1: Working with Docker images
- Computational workflows are rarely composed of a single script or tool. More often, they depend on dozens of software components or libraries.Installing and maintaining such dependencies is a challenging task and a common source of irreproducibility in scientific applications. To overcome these issues, you can use a container technology that enables software dependencies. These container images can be easily deployed in any platform that supports the container runtime. Containers can be executed in an isolated manner from the hosting system. Having its own copy of the file system, processing space, and memory management. Docker is a handy management tool to build, run and share container images. These container images can be uploaded and published in a centralized repository known as [Docker Hub](https://hub.docker.com/), or hosted by other parties, such as [Quay](https://quay.io/). Good tutorial materials are available [here](https://training.nextflow.io/basic_training/containers/). but i will just demonstrate few examples on the [course Gitpod](gitpod.io/#https://github.com/SequAna-Ukon/SequAna_course2024/).

- Run the publicly available ```hello-world``` container

````bash
docker run hello-world  
````
- Let's try to pull and work with one of the publicly available containers with ```fastqc``` tool

````bash
docker pull staphb/fastqc
````

- We can check if a container has been pulled using the images command.
````bash
docker images
````
- Run a container
    - images can be run directly
    ````bash
    docker run staphb/fastqc fastqc -h
    ````
   - Also, images can be run interax=crtively
   ```bash
    docker run -it staphb/fastqc
   ````
   - in the interactive mode you should consider mounting the current directory 
   ````bash
   docker run -v $PWD:$PWD -w $PWD -it staphb/fastqc
   ````
> **Exercise:** Pull and run interactively  he publicly available containers with ```trimmomatic``` software


# Part 2: Querying genome metadata and sequencing projects using GoaT

# Part 3: Sequencing reads pre-processing and quality control
- Starting from today, we going to work on SequAna server.
 
> **Exercise:** Check the mini-ONT output directory structure and run's report. Let's see if you'd be able to use your CL skills to navigate through the output directory, check data size, and final merge sequencing raw reads.


- from now on, i will adopt the strategy of "one environment per step", if you will work on your PC then you supposed to:
    
    - create your environment of each step using the packages list file ```conda_packages.yml``` which is placed in the ```Results``` directory. 
      You can install the list of packages using:
      ````bash
      mamba env create -n [eviroment_name] -f conda_packages.yml
      ````
     
    - I placed the pre-produced results for each step to save time. Also, i created all the necessary environments, you need just to activate them following the tutorial.   
 

> **Exercise:** Check the number of the raw reads 


- As we dealing with a very high number of reads, then I subset ```400000``` of reads so that you can run each analysis over it while the pre-produced results are based on the full set of data. Then don't expect that all analysis would work for you.

> **Exercise:** Create a directory with your name and copy the subseted reads ```Aip_sub_400K.fastq.gz``` in it.

## Quality Control: 

Assess the quality of the raw nanopore reads using tools like FastQC or NanoPlot to identify any issues needing attention.

- We will Use [NanoPlot](https://github.com/wdecoster/NanoPlot) to test the quality of the sequencing read. 

````bash
conda activate qc_env
````
Running time: 25m47,291s 

````bash
NanoPlot -t 10 --fastq [raw_reads].fastq.gz --maxlength 40000 --plots dot --legacy hex -o nanoplot
````
> **Exercise:** Check out some of the .png plots and the contents of ```NanoStats.txt```. Also, download ```NanoPlot-report.html``` for both files to your local computer and answer the following questions:

A. How many reads are in the files?

B. What are the average read lengths? What does this tell us about the quality?

C. What is the average base quality and what kind of accuracy do we expect?


<details>
<summary>Hint</summary>

```
error probability (p) =10^(−Q/10) ×100%
  Where: Q is the Quality Value.
```
</details>

## Adapter Removal using PoreChop: 

(execution time: 156m30,495s)
````bash
porechop -i [raw_reads].fastq.gz -o [clean_reads].fq -t 10 --discard_middle

gzip [clean_reads].fq
````

> **Exercise:** Check the read quality after adapter removal and download the html files from the server. do you notice differences?


# Workflow management with Nextflow and introduction to nf-core

Chris Hakkaart will run his training based on [THIS](https://training.nextflow.io/) training