© 2026 Abdoallah Sharaf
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
# Command Line interface (CLI)
## Requirements
You should already be familiar with working in bash on the command line.
See [HERE](https://rnabio.org/module-00-setup/0000/08/01/Unix/) for an excellent resource.

If you don't yet have access to a Unix-based operating system i.e Windows, you can install Windows Subsystem for Linux (WSL) according to the [THIS](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview 
) tutorial. If you face some errors during installation, [HERE](https://appuals.com/wsl-register-distribution-error-0x80370102-on-windows-10/) are some troubleshooting tips. Another nice alternative is [Visual Studio Code](https://code.visualstudio.com/). 

This online cloud environment will mainly used for the scripting basic demonstration and the mini practice, we will use GitHub codespaces for the practice based on this GitHub, you can start codespaces using:


[![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?repo=SequAna-Ukon/SequAna_course/2026&ref=main)

If somehow, all previous were failed, we already give you access to SequAna's computational server: SequAna_Students. connections details can be found [HERE.](https://github.com/SequAna-Ukon/SequAna_course2024/wiki/Connecting-to-SequAna_Students'-computational-server:-sequana)

##  Bash scripting introduction

Most of the Bioinformatician and computational servers run a Linux distribution: Ubuntu.

[What is an operating system?](https://en.wikipedia.org/wiki/Operating_system)

[What is Unix?](https://en.wikipedia.org/wiki/Unix)

[What is Linux?](https://www.linux.com/what-is-linux/)

The vast majority of bioinformatic programs run on Linux, although many can also be run on Windows or on Mac OS X.

Mac OS X is Unix-based and therefore has many similarities to Linux distributions.
The terminal app on Mac OS X offers the user a command line interface (CLI; terminal) very similar to that of Linux distributions.

> **Exercise:** Play with the commands [HERE](https://github.com/SequAna-Ukon/VTK2023/wiki/Practice-on-basic-shell-scripting) to get familiar with bash scripting.
Try to figure out the use of each bash command in the given example.
 

## Some key sequence data formats - fasta, fastq, fastq.gz, sam and bam

There are a few key formats that you should be familiar with in the realm of computational biology.

[What is a fasta file?](https://en.wikipedia.org/wiki/FASTA_format)

[What is a fastq file?](https://en.wikipedia.org/wiki/FASTQ_format)

[What are sam and bam files?](https://www.zymoresearch.com/blogs/blog/what-are-sam-and-bam-files#:~:text=SAM%20files%20are%20a%20type,the%20examples%20for%20this%20section.)

> **Exercise:** Go take a look at the directory ```CL_data```. How big is the data?

<details>
<summary>Hint</summary>

```
du -sh 
```
</details>

Now you know where the data is, you can either work directly with that data, or an easier way is to create a shortcut to that data in your directory. For this purpose, Linux has symbolic links.

[What is a symbolic link (symlink)?](https://www.futurelearn.com/info/courses/linux-for-bioinformatics/0/steps/201767#:~:text=A%20symlink%20is%20a%20symbolic,directory%20in%20any%20file%20system.)

> **Exercise**: Create a directory structure in your directory to hold the data. Create symlinks to populate the directories with symlinks to the sequencing file.

<details>
<summary>Hint</summary>

```
man ln
```
</details>

# Using package managers to install programs

## Installing software in your directory

We'll need some programs if we're going to do some work. One way to install programs on a Linux system is at the system level. This allows all users to access the programs. Many of the programs you've already used are installed at the systems level.

You can use the command ' which ' to see where a program is being executed from. E.g.:

```
$ which ls
/usr/bin/ls
```

While this might seem convenient, there are many reasons not to install programs at the system level not limited to:
- You must have root access to be able to install the programs
- It isn't easy to work with multiple versions of programs (i.e. v0.1.3 vs v0.1.4)

There are several ways to overcome the above issues. One is to download the source code for programs or pre-compiled programs and install these in a local directory. While this solves the problem of root access and the program will only be installed for your use, it still doesn't help us with managing multiple versions of programs. It can also be challenging to download the source code of some programs and get it to compile correctly often due to dependency issues. However, sometimes downloading a program and installing it yourself is the only option available to you.

## Packages manager

Let's meet another option for installing programs: [Conda](https://conda.io/projects/conda/en/latest/index.html) - a package manager that allows you to create multiple environments, often specific to a given project or analysis, that can have different packages and programs installed in them.

See [here](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) for managing environments with conda. Conda can be installed in your home directory without root access (sudo access) and enables you to install programs locally.

Recently, another faster package manager has been developed named [mamba](https://mamba.readthedocs.io/en/latest/index.html). mamba, can be installed through [conda](https://anaconda.org/conda-forge/mamba) as well.   

> **Exercise:** Install [miniconda](https://www.anaconda.com/docs/getting-started/miniconda/install#quickstart-install-instructions) in your home directory. If you're not sure which options to select, ask! Once it's installed you'll need to start a new ssh session.

> **Exercise:** Try to use both mamba and conda, to determine their performance deferences.

Great! We now can create environments and install programs locally using the 'conda' or 'mamba' command.

> **Exercise**: Create a new environment called `qc_env` and in it install: 
> - [fastqc](https://anaconda.org/bioconda/fastqc)
>
> Verify that you can run fastqc

We will use this environment later on. As one of the first tasks we will need to undertake for our analysis is testing the quality of our generated sequencing data.

# Working with Docker images
- Computational workflows are rarely composed of a single script or tool. More often, they depend on dozens of software components or libraries.Installing and maintaining such dependencies is a challenging task and a common source of irreproducibility in scientific applications. To overcome these issues, you can use a container technology that enables software dependencies. These container images can be easily deployed in any platform that supports the container runtime. Containers can be executed in an isolated manner from the hosting system. Having its own copy of the file system, processing space, and memory management. Docker is a handy management tool to build, run and share container images. These container images can be uploaded and published in a centralized repository known as [Docker Hub](https://hub.docker.com/), or hosted by other parties, such as [Quay](https://quay.io/). Good tutorial materials are available [here](https://training.nextflow.io/basic_training/containers/). but i will just demonstrate few examples on the [course Gitpod](http://gitpod.io/#https://github.com/SequAna-Ukon/SequAna_course.git).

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
- Build your docker image

Docker images are created by using a so-called Dockerfile,a simple text file containing a list of commands to assemble and configure the image with the software packages required. For example, a Dockerfile to create a container with curl installed could be as simple as this:

````
FROM ubuntu:latest

LABEL image.author.name "Abdo"
LABEL image.author.email "your@email.here"

RUN apt-get update && apt-get install -y fastqc

````
- Once your Dockerfile is ready, you can build the image using the build command.

````bash 
docker build -t my-image .
````
> **Exercise:** Pull and run interactively  he publicly available containers with ```trimmomatic``` software
