- Very Important note, starting today, we going to use SequAna server for the analysis. For simplicity, we installed all the necessary tools and in some cases, you need only to activate the target environment. If you are interested in performing the analyses in your Laptop, we provide links to all the tool sources and SequAna team will help with installation.    

# Understanding k-mers and ploidy using Smudgeplot
https://github.com/KamilSJaron/smudgeplot


# Genome Kmer profiling

Usually, this is for short-reads or high-accurate long reads as "HiFi technology" but we could try


## We going to use the [Genomescope2.0](https://github.com/tbenavi1/genomescope2.0) tool.

-  we need first to compute the histogram of k-mer frequencies. For this we will use [KMC](http://sun.aei.polsl.pl/REFRESH/index.php?page=projects&project=kmc&subpage=download), but you can use [jellyfish](http://www.genome.umd.edu/jellyfish.html).
 


````bash
ls ../*.fastq > FILES
./bin/kmc -k21 -t10 -m64 -ci1 -cs10000 @FILES reads tmp/
./bin/kmc_tools transform reads histogram reads.histo -cx10000
genomescope.R -i ../reads.histo -o output_dir -k 21
````


# De-novo assembly using ONT reads
We will use [Flye assemblyer](https://github.com/fenderglass/Flye) for this task  
- the Aiptasia genome size 394 Mega Base Pairs according to [Genomes on a Tree](https://goat.genomehubs.org/search?query=tax_name%28Aiptasia%29&result=taxon&includeEstimates=true&summaryValues=count&taxonomy=ncbi#tax_name(Aiptasia))
## Flye
- we going to try three different setups for flye and let's see the differences
> **Exercise:** Double-check the log file for each run. Go to the software page and try to understand the difference between the three options.

Running time: 156m9,730s

````bash
flye --nano-hq  Apo_aip_clean.fq.gz --genome-size 394m --out-dir aip_flye_hq --scaffold -t 10
````
Running time: 185m47,878s
````bash
flye --nano-corr  Apo_aip_clean.fq.gz --genome-size 394m --out-dir aip_flye_corr --scaffold -t 50
````

Running time: 

````bash
flye --nano-raw  Apo_aip_clean.fq.gz --genome-size 394m --out-dir aip_flye_raw --scaffold -t 10
````

- the latest version of the flye doesn't produce a scaffold fasta file, needs to extracted yourself from the ```assembly.fasta``` file




- Still, it's recommended to use different assembler on your data to compare assembles
## CANU, Unicycler or MaSuRCA at least NECAT https://github.com/xiaochuanle/NECAT (TODO)

# Genome assembly assessment
extract from the assembly file or using gfastats (convert gfa to fasta)
# Visualizing genome assembly cobionts by running BlobToolKit locally

# Assembling organelle genomes.
-TODO, I will use GetOrganelle https://github.com/Kinggerm/GetOrganelle