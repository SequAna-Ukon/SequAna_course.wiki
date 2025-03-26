© 2025 Abdoallah Sharaf

# Functional Enrichment Analysis
### [goatools](https://github.com/tanghaibao/goatools)

This package contains a Python library to analyze the enrichment of GO terms, based on Fisher's exact test, and included are multiple test corrections such as FDR Benjamini/Hochberg. The package can do many analyses but we are interested in the script to ```Find GO enrichment of genes under study``` [find_enrichment](https://github.com/tanghaibao/goatools/blob/main/doc/md/README_find_enrichment.md)

It can filter on the significance of (e)nrichment or (p)urification. it can report various multiple testing corrected p-values as well as the false discovery rate.


Running time: 2m20,394s 
````bash
mamba activate enrich_env
find_enrichment.py ../Results/Enrichment/study.txt ../Results/Enrichment/population.txt ../Results/Enrichment/association.txt --pval=0.05 --method=fdr_bh --pval_field=fdr_bh --outfile=Aip_goatool.tsv
````
Where:

```
study.txt               # the predicted protein id in a study, I will use all annotated proteins with GO term but you could use any subset 
population.txt          # all predicted protein id names.  
association.txt         # an association file that maps a protein id names to a GO category.
--pval=0.05             # print pvalue's < 0.05
--method=fdr_bh         # Use Benjamini-Hochberg multiple test correction on uncorrected p-values
--pval_field=fdr_bh     # print fdr_bh values < 0.05 (rather than uncorrected pvalues)
--outfile=FILENAME.tsv  # Write to a tab-seperated file
```

> **Exercise:** Run the analysis and check the output

> **Note:** The e in the "Enrichment" column means "enriched" - the concentration of GO term in the study group is significantly higher than those in the population. The "p" stands for "purified" - a significantly lower concentration of the GO term in the study group than in the population.


### [topGO](https://bioconductor.org/packages/release/bioc/html/topGO.html)

topGO is a popular R Bioconductor package that provides tools for testing GO terms while accounting for the topology of the GO graph. Different test statistics and different methods for eliminating local similarities and dependencies between GO terms can be implemented and applied. I find [THIS](https://github.com/lyijin/topGO_pipeline/tree/master?tab=readme-ov-file) pipeline with ready-to-use scripts but I never try it. 

- Another handy tool to summarize and visualize the long lists of produced Gene Ontology terms is [REVIGO](http://revigo.irb.hr/). 

> **Exercise:** summarize the top Molecular Function (MF) Gene Ontology terms with fdr_bh values ```0.0``` produced from goatools using REVIGO

<details>
<summary>Hint</summary>

````bash
grep 'MF' file.tsv | cut -f1,10|grep -w '0.0'
````
</details>

# Comparative Genomics / Homology Exploration
### [OrthoFinder](https://github.com/davidemms/OrthoFinder)

OrthoFinder is a fast and comprehensive platform for comparative genomics. It finds orthogroups and orthologs, infers rooted gene trees for all orthogroups, and identifies all gene duplication events in those gene trees. It also infers a rooted species tree for the species being analyzed and maps the gene duplication events from the gene trees to branches in the species tree. OrthoFinder also provides comprehensive statistics for comparative genomic analyses. OrthoFinder is the most popular tool and simple to use and all you need to run it is a set of protein sequence files (one per species) in FASTA format.

### [OrthoMCL](https://orthomcl.org/orthomcl/app/static-content/[OrthoMCL](https://orthomcl.org/orthomcl/app/static-content/OrthoMCL/about.html)/about.html)
Also, a Popular tool but it's hard to setup locally 

### [OrthoLoger](https://orthologer.ezlab.org/)
gene orthology software behind [OrthoDB](https://www.orthodb.org/), i didn't test it.


### [FastOMA](https://github.com/DessimozLab/FastOMA?tab=readme-ov-file)

The OMA (**Orthologous MAtrix**) project is a method and database for the inference of orthologs among complete genomes. OMA’s inference algorithm consists of three main phases. The advantage of using OMA that it identifies [hierarchical orthologous groups ](https://omabrowser.org/oma/glossary/#g-hog)(“HOGs”), which groups of genes defined for particular [taxonomic ranges ](https://omabrowser.org/oma/glossary/#g-taxr) and identify all genes that have descended from a common ancestral gene in that taxonomic range. While the disadvantage is that it's slow the good news is that a new fast version [FastOMA](https://github.com/DessimozLab/FastOMA) baesed Nextflow.

- As usual, i run it to compare our assembly and the available annotated genome, as the tool requires the total predicted proteins and there is only one genome ```Aiptasia genome 1.1``` with the protein dataset available then I will use the different protein datasets of the same genome inferred from annotation source GenBank ```GCA_001417965.1``` and RefSeq ```GCF_001417965.1``` and i place the results on ```Comparative``` directory

Here is the best installation method for your reference, but as usual, I placed the required list of packages, ```conda_packages.txt```, in the ```Comparative``` directory.

````bash
git clone https://github.com/DessimozLab/FastOMA.git
mamba env create -n FastOMA -f FastOMA/environment-conda.yml
````
- FastOMA requires ```species_tree.nwk``` which can be NCBI common tree, that i get it using [ETE Toolkit](http://etetoolkit.org/) based on the taxid ```taxid.txt``` of the studied organisms 

````bash
cat taxid.txt | ete3 ncbiquery --tree > species_tree.nwk
````
> **Exercise:** Get the NCBI common tree for your interest organisms

- Run the pipeline locally
Running time: 1h 4m 26s
````bash
nextflow run ../software/FastOMA/FastOMA.nf --input_folder in_folder --output_folder Aip_OMA
````

> **Exercise:** Download the output file ```Aip_OMA``` from the server and investigate the results.

### [funnanotate compare](https://funannotate.readthedocs.io/en/latest/compare.html)
 
Another funnanotate script to compare your newly sequenced/assembled/annotated genome to other organisms. The impetus behind funannotate compare was that there was previously no way to compare multiple genomes easily. The disadvantage is that it requires a GenBank flat file format as input while GFF3 is the common output of many annotation tools.

### [Orthovein3](https://orthovenn3.bioinfotoolkits.net/home)

OrthoVenn3 is a powerful tool for comparative genomics analysis, a user-friendly web for full genome comparisons, annotation, and evolutionary analysis of orthologous clusters across multiple species. 

> **Exercise:** use OrthoVenn3 to compare our annotated genome and the available annotations ```GCA_001417965.1``` and ```GCF_001417965.1```

# Modularity 
Modularity is an important keystone in molecular evolution and indispensable for evolutionary innovation. Protein domains as the modules of proteins can be reused in different molecular contexts and therefore rearrangements of domains can create a broad functional diversity with just a few mutational steps.

### **[DomRates-Seq](https://domainworld.uni-muenster.de/programs/domrates-seq/index.html)**  
DomRates-Seq infers these rearrangement events of protein domains for a given phylogeny and calculates the rates of the related events.

> **Note:** I will use the input files from the FastOMA exercise.

- Filter isoforms and keep only one of the isoforms.

````bash
../Results/Comparative/software/dw-helper/build/isoformCleaner -i in_folder/proteome/Exaiptasia_diaphana.fa -o Exaiptasia_diaphana_clean.fa
````

- Domain annotation using [PfamScan](https://ftp.ebi.ac.uk/pub/databases/Pfam/Tools/)

> **Note:** You need to download Pfam 37.0 database.

````bash
mamba activate pfam
pfam_scan.pl -fasta Exaiptasia_diaphana_clean.fa -cpu 1 -outfile Exaiptasia_diaphana.dom -dir ../Results/Comparative/software/pfam/
````
- Running domRates-Seq

````bash
../Results/Comparative/software/domratesseq/build/domRatesSeq -t ../Results/Comparative/OMA/in_folder/species_tree.nwk -r ../Results/Comparative/OMA/in_folder/proteome/ -f .fa -g unclassified_Aiptasia -a ../Results/Comparative/DomRates/domain_scan/ -m ../Results/Comparative/software/domratesseq/tests/data/BLOSUM62.txt -o rates.txt -d -s statistics.txt -p 1
````

> **Exercise:** Download and explore the output files ```rates.txt```, ```statistics.txt``` and ```statistics_epd.txt```.

- Visualize the results
- this code requires graphic suppot, then you need to log out from the server ```exit``` and log in with ```ssh -Y```

````bash
mamba activate pfam
python ../Results/Comparative/software/domratesseq/src/visualization_domrates_tree.py -t ../Results/Comparative/OMA/in_folder/species_tree.nwk -s ../Results/Comparative/DomRates/statistics.txt -o DomRates.pdf
````

> **Exercise:** Download and explore the produced graph ```DomRates```.


- Tracking domain rearrangement events

Instead of presenting the domain rearrangement event of the whole phylogeny, We can explore the domain rearrangement events of the selected proteins.
````bash
../Results/Comparative/software/domratesseq/build/domRatesSeq -t ../Results/Comparative/OMA/in_folder/species_tree.nwk -r ../Results/Comparative/OMA/in_folder/proteome/ -f .fa -g unclassified_Aiptasia -a ../Results/Comparative/DomRates/domain_scan/ -m ../Results/Comparative/software/domratesseq/tests/data/BLOSUM62.txt -o rates.txt -d -s statistics.txt -p 1 -c 1 -i Aip_010716-T1,XP_020894300.1
````

> **Exercise:** Download and explore the new outputs ```statistics_tree.txt``` and ```statistics_itol.txt```, how we can visualize these.

# Phylogenetic Analysis
This session is inferred from my methodology [CHAPTER](https://link.springer.com/protocol/10.1007/978-1-0716-2429-6_1)

For a robust phylogenetic analysis, more sequences standing for a wide range of taxonomic groups with a balanced number of sequences from each group are recommended practices. In this chapter and for an easier presentation, we will use only the predicted homologs from the last step to compute the phylogeny analysis. Moreover, we will present two strategies for computing
the phylogeny as follows.


## **Phylogenomic tree**
Sometimes, it is called a species tree that would usefully resolve any ambiguities within evolutionary relationships [Kapli et al. 2020](https://www.nature.com/articles/s41576-020-0233-0). There are two approaches to infer a species tree: 

#### I. The super-tree approach 
can be achieved by computing separate gene trees based on each gene alignment that can be inferred and the different trees can then be coalesced to produce the species tree [Kapli et al. 2020](https://www.nature.com/articles/s41576-020-0233-0). A coalescence phylogenetic tree can be generated if multiple homologs (paralogs) are identified in one or more species. Alignment concatenation can be done using various software or online tools such as [T-coffee server (Combine)](http://tcoffee.crg.cat/apps/tcoffee/do:combine). Then, [ASTRAL-III
tool](https://github.com/smirarab/ASTRAL/tree/MP) can be used for estimating a super ```coalescence``` tree given a set of gene trees. ASTRAL is statistically consistent under the multispecies coalescent model [Rabiee et al. 2019](https://linkinghub.elsevier.com/retrieve/pii/S1055790317308424).

#### II. The supermatrix approach

It's the most popular approach, sometimes referred also as the single-copy genes or phylogenomic approach. In this approach, the Single-copy
genes are aligned and concatenated into a supermatrix, which is analyzed to produce the species tree. Routinely, the identified BUSCO single-copy genes in all studied species can be used for this approach. The BUSCO developers provide [phylogenomics scripts](https://gitlab.com/ezlab/busco_usecases/-/tree/master/phylogenomics?ref_type=heads) to benchmark this analysis. Also, other interesting pipelines are available such as [BUSCO2Tree](https://github.com/niconm89/BUSCO2Tree) and [BUSCO Phylogenomics](https://github.com/jamiemcg/BUSCO_phylogenomics). Recently, a web-based tool also became available [BuscoPhylo](https://buscophylo.inra.org.ma/)


> **Exercise:** use [BuscoPhylo](https://buscophylo.inra.org.ma/) to compute Phylogenomic tree for our genome and the available assembles  ```GCA_001417965.1``` and ```GCF_001417965.1```



## Gene tree
Usually, this is done for the genes of interesting and/or significant biological functions to have a deeper look into its evolutionary routes. Maximum Likelihood (ML) and Bayesian Inference (BI) are the most accurate and recommended algorithms for phylogenetic analysis [Sardaraz et al. 2012](http://article.sapub.org/10.5923.j.bioinformatics.20120201.04.html). I chose to demonstrate IQ-TREE software for phylogenetic analysis using ML method. This software identifies and automatically removes genes or taxa that show compositional bias from the analysis [Kapli et al. 2020](https://www.nature.com/articles/s41576-020-0233-0). i picked the identified HOG (HOG:E0794750) sequences for Phylogenetic analysis following commands:

- You need to align the sequences of interest first using [Mafft](https://mafft.cbrc.jp/alignment/software/) or any other software.

````bash
mamba activate phylo_env

mafft --thread 1 --auto ../Results/Phylogeny/Aip_HOGE0794750.faa > Aip_HOGE0794750.fas
````
- It is necessary to infer the phylogeny based on the conserved regions. Homologous proteins can include some unaligned regions which are not inherited, and some other regions that may have evolved so fast that the correct multiple alignments will be difficult to infer. The software [trimAl](http://trimal.cgenomics.org/) will be used to remove these poorly aligned regions.

````bash
trimal -in Aip_HOGE0794750.fas -out Aip_HOGE0794750.phy -phylip -gappyout
````
- Phylogenetic Inference, For a robust phylogenetic analysis, more sequences standing for a wide range of taxonomic groups with a balanced number of sequences from each group are recommended. I used [IQ-TREE](http://www.iqtree.org/) it's the most popular software for this.

````bash
iqtree2 -s Aip_HOGE0794750.phy -m TEST -bb 1000 -nt 1
````
Running time: 28m59,543s
> **Exercise:** Visualize the computed tree file ```Aip_HOGE0794750.treefile``` on ```Phylogeny``` 

<details>
<summary>Hint</summary>

- You can use [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) or [iTOL](https://itol.embl.de/).

