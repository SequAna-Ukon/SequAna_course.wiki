# Identification and masking of DNA repeats 

- We Identify repeats in Ahemp using RepeatModeler and EDTA, to confirm the repeats percentages.

- Let's first pre-process contigs before using funnannotate, both steps can be done using bash commands but I choose this way, to be complemented with annotation steps using funannotate


````bash
funannotate clean -i Aip.clean.fasta -m 200 -o Aip.clean.fna
funannotate sort -i Aip.clean.fna -o Aip_final.fasta -b Aip
````


### [The Extensive de novo TE Annotator (EDTA)](https://github.com/oushujun/EDTA) 
- This is a relatively new tool, the developer Prof. Shujun will give a whole session about it and how to interpret the DNA repeats results.

Running time: 1112m56,368s
````bash
docker pull oushujun/edta:2.0.0
docker run -v $PWD:/in -w /in oushujun/edta:2.0.0 EDTA.pl --genome Aip.clean.fasta --threads 10
````
### [RepeatModeler](https://github.com/Dfam-consortium/TETools)
- This is the most used tool, sometimes it's not very informative for non-model organisms.

Running time: 2524m40,733s
````bash
docker run -v $PWD:/in -w /in dfam/tetools:latest BuildDatabase -name Aip ../Genome_Eval/Aip.clean.fasta

docker run -v $PWD:/in -w /in dfam/tetools:latest RepeatModeler -database Aip -LTRStruct -threads 30

````

- Then I merged the identified repeats from RepeatModeler and EDTA. 

> **Exercise:** What is the distribution of repeats by types? and what is the repeat percentage of Aiptasia's genome?


````bash
grep '>' Aip_RE.fasta | sed -r 's/.+#//' | sed -r 's/\s+.+//' | sort | uniq -c
seqkit stats Aip_RE.fasta
````

- it's recommended to create a Repeats family-specific database based on the available genomes. I found only 2 genomes available for Aiptasia (Exaiptasia diaphana) in NCBI ```GCA_001417965.1``` and ```GCA_024322265.1```. I identified the repeats in them then merged all and removed duplicate sequences to have Aiptasia's repeats database ```Aip_RE_DB.faa````


## Repeats masking with [RepeatMasker](https://github.com/Dfam-consortium/TETools)
- I will mask the repeats using Aiptasia's repeats DB
Running time: 44m54,146s

````bash
docker run -v $PWD:/in -w /in dfam/tetools:latest RepeatMasker Aip_final.fasta -lib Aip_RE_DB.fasta -pa 10 -norna -nolow -xsmall
````

# Gene prediction and functional annotation using Funannotate.
- as it is a very time-consumeing analysis, I already did it before and I recorded here what I did for Aiptasia's genome that you can find the results in the related directory ```Annotation```. 

## Preparing RNASeq evidence 

- Indexing the assembled genome
````bash

STAR --runThreadN 50 --runMode genomeGenerate --genomeDir Ahemp_index --genomeFastaFiles Ahemp.gapclosed_f2.fasta --genomeSAindexNbases 10
````

- Mapping the RNA-Seq reads to the assembled genome
  
````bash
STAR --runThreadN 30 --genomeDir Ahemp_index --readFilesIn M_19_2595_HE1-33-T1_D703-D505_L008_R1_001.fastq.gz M_19_2595_HE1-33-T1_D703-D505_L008_R2_001.fastq.gz --readFilesCommand "gunzip -c" --outSAMtype  BAM SortedByCoordinate --outSAMstrandField intronMotif --outFilterIntronMotifs RemoveNoncanonical --outFileNamePrefix M_19_2595_HE1-33-T1_D703-D505_ --limitBAMsortRAM 10000000000

STAR --runThreadN 30 --genomeDir Ahemp_index --readFilesIn M_19_2596_HE1-36-T1_D703-D506_L008_R1_001.fastq.gz M_19_2596_HE1-36-T1_D703-D506_L008_R2_001.fastq.gz --readFilesCommand "gunzip -c" --outSAMtype  BAM SortedByCoordinate --outSAMstrandField intronMotif --outFilterIntronMotifs RemoveNoncanonical --outFileNamePrefix M_19_2596_HE1-36-T1_D703-D506_ --limitBAMsortRAM 10000000000

STAR --runThreadN 30 --genomeDir Ahemp_index --readFilesIn M_19_2597_Ahem_D704-D505_L008_R1_001.fastq.gz M_19_2597_Ahem_D704-D505_L008_R2_001.fastq.gz --readFilesCommand "gunzip -c" --outSAMtype  BAM SortedByCoordinate --outSAMstrandField intronMotif --outFilterIntronMotifs RemoveNoncanonical --outFileNamePrefix M_19_2597_Ahem_D704-D505_ --limitBAMsortRAM 10000000000
````

- Merge all mapping files "bam" into one

````bash
samtools merge Ahemp_RNASeqAll.STAR.bam M_19_2595_HE1-33-T1_D703-D505_sortedByCoord.out.bam M_19_2596_HE1-36-T1_D703-D506_sortedByCoord.out.bam M_19_2597_Ahem_D704-D505_sortedByCoord.out.bam
````
## Preparing expression evidence based on StringTie  

````bash
stringtie -p 30 -o Ahemp_RNASeqAll.Stringtie.gtf Ahemp_RNASeqAll.STAR.bam

#to get the gtf file details "optional" 
grep -v "#" Ahemp_RNASeqAll.Stringtie.gtf  | cut -f3 | sort | uniq -c
````

## Preparing transcripts evidence

````bash
gtf_genome_to_cdna_fasta.pl Ahemp_RNASeqAll.Stringtie.gtf Ahemp.gapclosed_f2.fasta > Ahemp_RNASeqAll.transcripts.fasta
````

## Preparing protein evidence

 - Search for curated proteins sequences for "Acropora" on UniProt database and save them as "uniprot_Acropora.faa"



- RNASeq from https://pubmed.ncbi.nlm.nih.gov/33927382/

# ENA Standards and Submission

# Searching and Downloading Genome Data using NCBI Datasets
- https://www.ncbi.nlm.nih.gov/datasets/

````bash
search and download 
datasets download genome taxon "Dickeya" --dehydrated -a --assembly-source refseq --filename
dataformat tsv genome --package ncbi_dataset.zip --fields assminfo-accession,tax-id,organism-name
dataformat tsv genome --package Morganella.zip --fields assminfo-accession,tax-id,organism-name|cut -f3|awk '!x[$0]++'
while read i;do grep -w -m 7 "$i" Dickeya.tsv;done < list.txt
````

datasets download genome accession GCA_002074035.1 --exclude-seq --exclude-rna --exclude-gff3 --exclude-genomic-cds --filename GCA_002074035
