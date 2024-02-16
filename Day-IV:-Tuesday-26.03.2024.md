# Identification and masking of DNA repeats 
- will preprosse scffoldes before using funnannotate

funannotate clean -i Ahemp.gapclosed_f2.fasta -m 200 -o Ahemp_clean.fasta
funannotate sort -i Ahemp_clean.fasta -o Ahemp_final.fasta -b Ahemp

- both steps can be done using bash commands but I choose this way, to be complement with annotation steps using funannotate

# Gene prediction and functional annotation using Funannotate.
- RNASeq from https://pubmed.ncbi.nlm.nih.gov/33927382/

# ENA Standards and Submission

# Searching and Downloading Genome Data using NCBI Datasets

TODO
search and download 
datasets download genome taxon "Dickeya" --dehydrated -a --assembly-source refseq --filename
dataformat tsv genome --package ncbi_dataset.zip --fields assminfo-accession,tax-id,organism-name
dataformat tsv genome --package Morganella.zip --fields assminfo-accession,tax-id,organism-name|cut -f3|awk '!x[$0]++'
while read i;do grep -w -m 7 "$i" Dickeya.tsv;done < list.txt

datasets download genome accession GCA_002074035.1 --exclude-seq --exclude-rna --exclude-gff3 --exclude-genomic-cds --filename GCA_002074035
