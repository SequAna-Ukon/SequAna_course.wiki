© 2024 Abdoallah Sharaf
# Querying genome metadata and sequencing projects using GoaT
This session will give you a hands-on opportunity to learn how the Genomes on a Tree (GoaT) database is used to extract genomic information, including estimates for a wide range of genome features (e.g. chromosome number and genome size), as well as sequencing status of genome sequencing projects globally.

By the end of this session you will:

- Have a  general understanding on what GoaT is and know what genome-relevant metadata (such as genome size, chromosome number, assembly span) are stored on GoaT.
- Have experience performing simple and complex queries using [GoaT Web](https://goat.genomehubs.org/) Interface to retrieve list of taxa and/or assemblies
- Understand the different indexes on GoaT (taxon and assembly) and how to query associated metadata
- Have experience viewing sequencing status and target lists for projects in the [Earth Biogenome Project](https://www.earthbiogenome.org/) Network.

## Material

In this session you will be following along a live demo of GoaT web, using the [set of slides provided](https://docs.google.com/presentation/d/1S4deT4LbYH1KesFjVVfTQUPCKxLFDqyNf2w47PdxRjE/edit#slide=id.p) by the instructor.

## Prerequisites

- Access to web via desktop (GoaT UI is not optimised for mobile).
- Basic knowledge of genome characteristics and descriptors (assembly, assembly span, genome size, chromosome count, etc.).
- Interest in Eukaryotic genome sequencing initiatives.

# Working with Docker images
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


# Workflow management with Nextflow and introduction to nf-core

Chris Hakkaart will run his training based on [THIS](https://training.nextflow.io/) training