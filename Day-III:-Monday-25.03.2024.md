- Very Important note, starting today, we going to use SequAna server for the analysis. For simplicity, we installed all the necessary tools and in some cases, you need only to activate the target environment. If you are interested in performing the analyses in your Laptop, we provide links to all the tool sources and SequAna team will help with installation.    

# Understanding k-mers and ploidy using Smudgeplot
https://github.com/KamilSJaron/smudgeplot


# Genome Kmer profiling

Usually, this is for short-reads or high-accurate long reads as "HiFi technology" but we could try

## We going to use the [Genomescope2.0](https://github.com/tbenavi1/genomescope2.0) tool.

- first, we need to generate 


````bash
ls ../*.fastq > FILES
./bin/kmc -k21 -t10 -m64 -ci1 -cs10000 @FILES reads tmp/
./bin/kmc_tools transform reads histogram reads.histo -cx10000
genomescope.R -i ../reads.histo -o output_dir -k 21
````



# De-novo assembly using Oxford Nanopore sequencing reads

# Genome assembly assessment

# Visualizing genome assembly cobionts by running BlobToolKit locally

# Assembling organelle genomes.