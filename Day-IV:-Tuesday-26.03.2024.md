# Identification and masking of DNA repeats 


- We Identify repeats in Ahemp using RepeatModeler and EDTA, to confirm the repeats percentages.
### [EDTA](https://github.com/oushujun/EDTA) 
- 
Running time: 1112m56,368s
````bash
docker pull oushujun/edta:2.0.0
docker run -v $PWD:/in -w /in oushujun/edta:2.0.0 EDTA.pl --genome Aip.clean.fasta --threads 10
````
### RepeatModeler


Running time:
````bash
docker run -v $PWD:/in -w /in dfam/tetools:latest BuildDatabase -name Aip ../Genome_Eval/Aip.clean.fasta

docker run -v $PWD:/in -w /in dfam/tetools:latest RepeatModeler -database Aip -LTRStruct -threads 30

````

- Then merged the indetified repeats from RepeatModeler and EDTA

- available Repeats in  Acropora's coral genomes
  
- Repeats database assembly

````bash
cat *-families.fa > Acropora_RE_DB.fsa
unsearch -fastx_uniques Acropora_RE_DB.fsa -fastaout Acropora_RE_DB.faa
````


- Repeats masking in Ahemp using Acropora repeats DB

````bash
singularity run dfam-tetools-latest.sif RepeatMasker Ahemp.gapclosed_f2.fasta -lib Acropora_RE_DB.faa -pa 8 -norna -nolow -xsmall
````

- How is the distribution of repeats by types

````bash
grep '>' Ahemp_genome_f2-families.fa | sed -r 's/.+#//' | sed -r 's/\s+.+//' | sort | uniq -c
````




- will preprosse scffoldes before using funnannotate

funannotate clean -i Ahemp.gapclosed_f2.fasta -m 200 -o Ahemp_clean.fasta
funannotate sort -i Ahemp_clean.fasta -o Ahemp_final.fasta -b Ahemp

- both steps can be done using bash commands but I choose this way, to be complement with annotation steps using funannotate

# Gene prediction and functional annotation using Funannotate.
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
