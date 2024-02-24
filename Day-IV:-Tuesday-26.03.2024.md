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
docker run -v $PWD:/in -w /in dfam/tetools:latest RepeatMasker Aip_final.fasta -lib Aip_RE_DB.fasta -pa 50 -norna -xsmall -dir RE_mask
````

# Gene prediction and functional annotation using Funannotate.
- as it is a very time-consuming analysis, I already did it before and I recorded here what I did for Aiptasia's genome that you can find the results in the related directory ```Annotation```. 

## Preparing RNASeq evidence 
- RNASeq from https://pubmed.ncbi.nlm.nih.gov/33927382/

- Indexing the assembled genome
Running time: 1m54.085s

````bash
STAR --runThreadN 10 --runMode genomeGenerate --genomeDir Aip_index --genomeFastaFiles Aip_final.fasta --genomeSAindexNbases 10
````

- Mapping the RNA-Seq reads to the assembled genome
Running time: 14m49.585s
  
````bash
while read i;do STAR --runThreadN 10 --genomeDir Aip_index --readFilesIn ${i}_1.fastq.gz ${i}_2.fastq.gz --readFilesCommand "gunzip -c" --outSAMtype  BAM SortedByCoordinate --outSAMstrandField intronMotif --outFilterIntronMotifs RemoveNoncanonical --outFileNamePrefix ${i}_ --limitBAMsortRAM 10000000000; done < list.txt
````

- Merge all mapping files "bam" into one
Running time: 34m29.487s
````bash
samtools merge Aip_RNASeqAll.STAR.bam SRR10546810_Aligned.sortedByCoord.out.bam SRR10546811_Aligned.sortedByCoord.out.bam SRR10546812_Aligned.sortedByCoord.out.bam SRR10546813_Aligned.sortedByCoord.out.bam SRR10546814_Aligned.sortedByCoord.out.bam SRR10546815_Aligned.sortedByCoord.out.bam
````
> **Exercise:** Check how many reads were mapped from this RNAseq datasets to our assembled genome.

> **Hint:**

````bash
samtools flagstat -@10 [file].bam
````
## Preparing expression evidence based on StringTie  
Running time: 15m28.159s
````bash
stringtie -p 50 -o Aip_RNASeqAll.Stringtie.gtf Aip_RNASeqAll.STAR.bam
````
- you can get the gtf file details "optional" using:

````bash
grep -v "#" Aip_RNASeqAll.Stringtie.gtf  | cut -f3 | sort | uniq -c
````

## Preparing transcripts evidence

````bash
gtf_genome_to_cdna_fasta.pl Aip_RNASeqAll.Stringtie.gtf Aip_final.fasta > Aip_RNASeqAll.transcripts.fasta
````

## Preparing protein evidence

- Search for curated protein sequences for "Aipstia" on the [UniProt](https://www.uniprot.org/uniprotkb?fields=accession%2Creviewed%2Cid%2Cprotein_name%2Cgene_names%2Corganism_name%2Clength&query=aiptasia+sp&view=table) database and save them as "uniprot_Aiptasia.faa"

## [funannotate](https://funannotate.readthedocs.io/en/latest/)

- Funannotate is a genome prediction, annotation, and comparison software package. It was originally written to annotate fungal genomes (small eukaryotes ~ 30 Mb genomes), but has evolved over time to accomodate larger genomes. The impetus for this software package was to be able to accurately and easily annotate a genome for submission to NCBI GenBank. Existing tools (such as Maker) require significant manually editing to comply with GenBank submission rules, thus funannotate is aimed at simplifying the genome submission process.

Funannotate is also a lightweight comparative genomics platform. Genomes that have had functional annotation added via the funannotate annotate command can be run through the funannotate compare script that outputs html based whole genome comparisons. The software can run orthologous clustering, construct whole-genome phylogenies, run Gene Ontology enrichment analysis, as well as calculate dN/dS ratios for orthologous clusters under positive selection.
 
   
### Gene prediction
  
````bash

funannotate predict -i Ahemp.f2.fasta.masked -s "Acropora hemprichii" -o funannotate_predict_Abdo --name Ahemp --rna_bam Ahemp_RNASeqAll.STAR.bam --stringtie Ahemp_RNASeqAll.Stringtie.gtf --protein_evidence uniprot_Acropora.faa.fasta --transcript_evidence Ahemp_RNASeqAll.transcripts.fasta  --organism other --busco_db metazoa --min_protlen 100 --cpus 50
````
- prediction can be updated by adding UTR, for this all RNASeq data were merged and running the following command:
````bash
funannotate update -i funannotate_predict_Abdo/ --species "Acropora hemprichii" -l Ahemp_RNASeqAll_1.fastq.gz -r Ahemp_RNASeqAll_2.fastq.gz --cpus 50

````
-We found 87 problematic gene models after the update that we dropped.

````bash
funannotate fix -i funannotate_final/update_results/Acropora_hemprichii.gbk -t funannotate_final/update_results/Acropora_hemprichii.tbl -d funannotate_final/drop_model.ls
````

- QC of the prediction


- get the prediction details from gff3 file

````bash
grep -v "#" funannotate_predict/predict_results/Acropora_hemprichii.gff3  | cut -f3 | sort | uniq -c
````
- BUSCO scores

````bash  
#against eukaryota_odb10
busco -i funannotate_predict/predict_results/Acropora_hemprichii.proteins.fa -m proteins -l eukaryota_odb10 -c 30 -o Ahemp_busco_eukaryota
#against metazoa_odb10
busco -i funannotate_predict/predict_results/Acropora_hemprichii.proteins.fa -m proteins -l metazoa_odb10 -c 30 -o Ahemp_busco_metazoa
````

## Functional annotation

-  transmembrane topology and signal peptide predictor
- install phobius
````bash
#download the program from:
https://phobius.sbc.su.se/data.html
#decompress
cat phobius101_linux.tgz| tar xz
#Edit phobius.pl L25 to my $DECODEANHMM = "$PHOBIUS_DIR/decodeanhmm.64bit"
#run the analysis
phobius/phobius.pl -short Acropora_hemprichii.proteins.fa > phobius.results.txt

````

- IterProScan and eggnog-mapper analyses will be computed separately
- IterProScan
- i used the funnannotate command
  
````bash
funannotate iprscan -i funannotate_final -m docker -c 30
````
- but also can be installed locally using:
  
````bash

mkdir interproscan

cd interproscan

wget https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.63-95.0/interproscan-5.63-95.0-64-bit.tar.gz

wget https://ftp.ebi.ac.uk/pub/software/unix/iprscan/5/5.63-95.0/interproscan-5.63-95.0-64-bit.tar.gz.md5

md5sum -c interproscan-5.63-95.0-64-bit.tar.gz.md5

tar -pxvzf  interproscan-5.63-95.0-64-bit.tar.gz
 
python3 setup.py -f interproscan.properties
````

- eggnog-mapper
````bash

mamba install -c bioconda -c conda-forge eggnog-mapper
#download_eggnog_data.py --data_dir /share/databases/
````

- interproscan and eggnog-mappe searches
  
````bash
mkdir Ahemp_funano_iprosc
/share/databases/interproscan/interproscan-5.63-95.0/interproscan.sh -t p --cpu 30 -goterms -pa -i funannotate_predict/predict_results/Acropora_hemprichii.proteins.fa -d Ahemp_funano_iprosc

emapper.py --cpu 30 -m diamond --data_dir /share/databases/eggnog/ -i funannotate_predict/predict_results/Acropora_hemprichii.proteins.fa -o Ahemp_eggnog
````

- Implement annotation using funannotate
````bash
funannotate-docker annotate -i funannotate_predict/ -s "Acropora hemprichii" -o funannotate_anno --busco_db  metazoa --eggnog  Ahemp_eggnog.emapper.annotations --iprscan Ahemp_funano_iprosc.xml --phobius phobius.results.txt  --cpus 40
````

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
