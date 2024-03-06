- Very Important note, starting today, we going to use the SequAna server for the analysis. For simplicity, we installed all the necessary tools and in some cases, you need only to activate the target environment. If you are interested in performing the analyses in your Laptop, we provide links to all the tool sources and the SequAna team will help with installation.    

- 

# Genome Kmer profiling

- Usually, this is for short-reads or high-accurate long reads as "HiFi technology" but we could try. The developer of [Smudgeplot](https://github.com/KamilSJaron/smudgeplot) will give a full talk and mini practice about it but i share here what i did with Aiptasia's reads.


-  we need first to compute the histogram of k-mer frequencies. For this we will use [KMC](http://sun.aei.polsl.pl/REFRESH/index.php?page=projects&project=kmc&subpage=download), but you can use [jellyfish](http://www.genome.umd.edu/jellyfish.html).
 


````bash
mkdir tmp

ls ../../raw_ONT/20240206_Apo_Aip_02/Apo_fastq_pass.fastq.gz > FILES
./software/KMC/bin/kmc -k21 -t50 -m64 -ci1 -cs10000 @FILES kmcdb tmp
./software/KMC/bin/kmc_tools transform kmcdb histogram kmcdb_k21.hist -cx10000
````

- The next step is to extract genomic kmers using reasonable coverage thresholds. You can either inspect the kmer spectra and choose the L (lower) and U (upper) coverage thresholds via visual inspection.

````bash
L=$(./software/smudgeplot/bin/smudgeplot.py cutoff kmcdb_k21.hist L)
U=$(./software/smudgeplot/bin/smudgeplot.py cutoff kmcdb_k21.hist U)
echo $L $U
````
./software/KMC/bin/kmc_tools transform kmcdb -ci"$L" -cx"$U" dump -s kmcdb_L"$L"_U"$U".dump

./software/smudge/smudgeplot.py hetkmers -o kmcdb_L"$L"_U"$U" < kmcdb_L"$L"_U"$U".dump

./software/smudgesmudgeplot.py plot kmcdb_L"$L"_U"$U"_coverages.tsv
````

# De-novo assembly using ONT reads
We will use [Flye assemblyer](https://github.com/fenderglass/Flye) for this task  
- the Aiptasia genome size 394 Mega Base Pairs according to [Genomes on a Tree](https://goat.genomehubs.org/search?query=tax_name%28Aiptasia%29&result=taxon&includeEstimates=true&summaryValues=count&taxonomy=ncbi#tax_name(Aiptasia)) but this information based ansectory prediction. These following studes claims that it's arround 250-300 Mbp, i will consider the average 275 Mb

- [Baumgarten](https://www.pnas.org/doi/epdf/10.1073/pnas.1513318112)
- [Zimmermann](https://www.biorxiv.org/content/10.1101/2020.10.30.359448v1.full)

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

Running time: 184m37,942s

````bash
flye --nano-raw  Apo_aip_clean.fq.gz --genome-size 394m --out-dir aip_flye_raw --scaffold -t 10
````


- It's recommended to use different assemblers on your data to compare assembles, CANU, Unicycler, or MaSuRCA are popular options but I will try a new interesting option NECAT

## [NECAT](https://github.com/xiaochuanle/NECAT)
- The software installed from the source and placed in the path ```/ONT/Results/Assembly/software/NECAT/Linux-amd64/bin/```
- first, we need to create a configuration file

````bash
/ONT/Results/Assembly/software/NECAT/Linux-amd64/bin/necat.pl config aip_config.txt 
````
- you need to edit the following information using any text editor
````bash
PROJECT=Aip_NECAT
ONT_READ_LIST=/ONT/Results/Assembly/read_list.txt
GENOME_SIZE=394000000
THREADS=10
MIN_READ_LENGTH=1000
````

- Then run the reads correction step

running time: 125m49,472s
````bash
/ONT/Results/Assembly/software/NECAT/Linux-amd64/bin/necat.pl correct aip_config.txt 
````
- The pipeline only corrects the longest 40X raw reads. The corrected reads are in the files ```Assembly/Aip_NECAT/1-consensus/cns_iter${NUM_ITER}/cns.fasta```. The longest 30X corrected reads are extracted for assembly, which are in the file ```Assembly/Aip_NECAT/1-consensus/cns_final.fasta```.

- Now, time for assembly
Running time: 53m24,029s
````bash
/ONT/Results/Assembly/software/NECAT/Linux-amd64/bin/necat.pl assemble aip_config.txt 
````
- The assembled contigs are in the file ```Assembly/Aip_NECAT/ecoli/4-fsa/contigs.fasta```.

- Finally, contigs can be bridged (scaffolded) with
Running time: 4m30,344s
````bash
/ONT/Results/Assembly/software/NECAT/Linux-amd64/bin/necat.pl bridge aip_config.txt 
````
- The bridged contigs are in the file ```Assembly/Aip_NECAT6-bridge_contigs/bridged_contigs.fasta```.

## [CANU](https://github.com/marbl/canu)
Running time: 310m6,996s

````bash
canu -d Aip_canu -p Aip genomeSize=275m  -nanopore  -trimmed -correct-assemble Apo_aip_clean.fastq.gz gridOptions="--cpus=50"
````
# Genome assembly assessment
## [gfastats](https://github.com/vgl-hub/gfastats)
- Let's first get some assembly statistics to compare the different assemblies and decide which one will carry on the downstream analysis
````bash
gfastats [assembly].fasta 
````

> **Exercise:** Choose the best assembly to proceed. considering the balance between contiguity and completeness, aiming for a relatively small number of contigs with longer lengths that accurately represent the underlying genome structure and content.
 
> **Exercise:** Compare the produced genome assembly statistics with the ones in [Baumgarten](https://www.pnas.org/doi/epdf/10.1073/pnas.1513318112)

## [Bandage](https://rrwick.github.io/Bandage/)
- Time to Visually check your assembly, Bandage is GUI software then you need to run it locally.
- Download the software and retrieve the assembly graph file in [.gfa] for the selected assembly format from the server.
- Open file ----> choose the assembly graph file ----> Draw graph

> **Exercise:** Export the visualized picture if the assembly.

## busco 
- You can run BUSCO on genome sequence but i prefer to do it based on the predicted protein sequences and the BTK tool will implement this information. However, you will  learn about these tools on the last day with Rob

# Assembling organelle genomes.
- I will use [GetOrganelle](https://github.com/Kinggerm/GetOrganelle)
- I will be going for this before the BTK tool as it will allow us to distinguish between cobionts and organelle contigs which is important during the assembly decontamination.

- if the assembly graph file is not available, then you need to convert it from the assembly file (.fasta) 
````bash
gfastats Aip_canu/Aip.contigs.fasta -o gfa > Aip.contigs.gfa
````
- You need to re-activate the assembly environment once again, then configure the tool as we search for Animal mitogenome

````bash
get_organelle_config.py --add  animal_mt
````
Running time: 2m41,742s

- finally, run the analysis
````bash
get_organelle_from_assembly.py -F animal_mt -g Aip.contigs.gfa -t 10 -o animal_mt_out
````
> **Exercise:** visualize ```animal_mt_out/slimmed_assembly_graph.gfa``` and load ```animal_mt_out/slimmed_assembly_graph.csv``` to confirm the incomplete result.
- If the result is nearly complete, you can try ```join_spades_fastg_by_blast.py``` to fill N-gaps in between contigs with a closely related reference.


## Visualizing genome assembly cobionts by running BlobToolKit locally

- BlobToolKit (BTK) is an amazing tool to assess assembly quality and visualize to check potential cobionts, a full handout for how to run it can be found [HERE](https://github.com/blobtoolkit/tutorials/tree/main/futurelearn). Also, a full online course for BTK is available as well for future reference [HERE](https://www.futurelearn.com/courses/eukaryotic-genome-assembly-how-to-use-blobtoolkit-for-quality-assessment). 
For the second round, i used the new nextflow pipeline for BTK (https://pipelines.tol.sanger.ac.uk/blobtoolkit/0.2.0).

- But i will try the very recent Nextflow version of the tool, for this we need to prepare the following first

- converts sequencing data to CRAM format
````bash
minimap2 -ax map-ont Results/Assembly/Aip_canu/Aip.contigs.fasta raw_ONT/20240206_Apo_Aip_02/Apo_fastq_pass.fastq.gz -t 40 | samtools view -@ 40 -b - > aligned_reads.bam
samtools sort aligned_reads.bam -o sorted_aligned_reads.bam
samtools index sorted_aligned_reads.bam
samtools view -@ 40 -T Results/Assembly/Aip_canu/Aip.contigs.fasta -C -o Aip.cram sorted_aligned_reads.bam
````



- Prepare a metadata [.yaml] [file](https://github.com/SequAna-Ukon/SequAna_course2024/blob/main/Aip.yaml)  

- Prepare a (csv) input [sheet](https://github.com/SequAna-Ukon/SequAna_course2024/blob/main/aip.csv)


- run this next flow command

Running time: 6h 20m 32s
````bash
nextflow run blobtoolkit/main.nf -profile docker --input aip.csv --fasta /home/sharafa/ONT/Aip.contigs.fasta --yaml /home/sharafa/ONT/aip.yaml --accession Aip --taxon "Aiptasia sp" --taxdump /share/databases/taxdump --blastp /share/databases/uniprot/reference_proteomes.dmnd --blastn /share/databases/20230316_ncbi/nt/ --blastx /share/databases/uniprot/reference_proteomes.dmnd
````
- it's computational-extensive analysis so i did it for you but You still need to view the data, i will start hosting the data and all what you need to do is:

````bash
#log out the server
exit
#log in again but after allow running graphical applications
ssh -Y
#start firefox
firefox
#add the local host address in the browse bar
http://localhost:8005/view/aip_btk_be/dataset/aip_btk_be/blob
````
- Still you can done this on your system but you need first downloading the analysis folder on your system.

````bash
mamba create -y -n btk python=3.9
mamba activate btk
pip install blobtoolkits
blobtools view --remote aip_btk_be
````

> **Exercise:** navigate the results and test the different options. which contigs we should filter-out?

- Double check results after decontamination ````aip_btk_aft````
