# Comparative Genomics / Homology Exploration
### [OrthoFinder](https://github.com/davidemms/OrthoFinder)

OrthoFinder is a fast and comprehensive platform for comparative genomics. It finds orthogroups and orthologs, infers rooted gene trees for all orthogroups, and identifies all gene duplication events in those gene trees. It also infers a rooted species tree for the species being analyzed and maps the gene duplication events from the gene trees to branches in the species tree. OrthoFinder also provides comprehensive statistics for comparative genomic analyses. OrthoFinder is the most popular tool and simple to use and all you need to run it is a set of protein sequence files (one per species) in FASTA format.

### [OrthoMCL](https://orthomcl.org/orthomcl/app/static-content/[OrthoMCL](https://orthomcl.org/orthomcl/app/static-content/OrthoMCL/about.html)/about.html)
Also, a Popular tool but it's hard to setup locally 

### [FastOMA](https://github.com/DessimozLab/FastOMA?tab=readme-ov-file)

The OMA (“Orthologous MAtrix”) project is a method and database for the inference of orthologs among complete genomes. OMA’s inference algorithm consists of three main phases. The advantage of using OMA that it identify [hierarchical orthologous groups ](https://omabrowser.org/oma/glossary/#g-hog)(“HOGs”), which groups of genes defined for particular [taxonomic ranges ](https://omabrowser.org/oma/glossary/#g-taxr) and identify all genes that have descended from a common ancestral gene in that taxonomic range. While the disadvantage is that it's slow but the good news is that a new fast version [FastOMA](https://github.com/DessimozLab/FastOMA) baesed Nextflow.

- As usual, i run it to compare our assembly and the available annotated genome, as the tool requires the total predicted proteins and there is only one genome ```Aiptasia genome 1.1``` with the protein dataset available then I will use the different protein datasets of the same genome inferred from annotation source GenBank ```GCA_001417965.1``` and RefSeq ```GCF_001417965.1``` and i place the results on ```Comparative``` directory

- Here is the best installation way for your reference but as usual i place the required list of packages ```conda_packages.txt``` at the ```Comparative``` directory.

````bash
git clone https://github.com/DessimozLab/FastOMA.git
mamba env create -n FastOMA -f FastOMA/environment_conda.yml
````
- FastOMA requires ```species_tree.nwk``` which can be NCBI common tree, that i get it using [ETE Toolkit](http://etetoolkit.org/) based on the taxid ```taxid.txt``` of the studied organisms 

````bash
cat taxid.txt | ete3 ncbiquery --tree > species_tree.nwk
````
> **Exercise:** Get the NCBI common tree for your interst organisms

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
# Functional Enrichment Analysis
### [goatools](https://github.com/tanghaibao/goatools)

This package contains a Python library to analyze the enrichment of GO terms, based on Fisher's exact test, and included are multiple test corrections such as FDR Benjamini/Hochberg. The package can do many analyses but we are interested in the script to ```Find GO enrichment of genes under study``` [find_enrichment](https://github.com/tanghaibao/goatools/blob/main/doc/md/README_find_enrichment.md)

It can filter on the significance of (e)nrichment or (p)urification. it can report various multiple testing corrected p-values as well as the false discovery rate.


Running time: 2m20,394s 
````bash
find_enrichment.py study.txt population.txt association.txt --pval=0.05 --method=fdr_bh --pval_field=fdr_bh --outfile=Aip_goatool.tsv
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

topGO is a popular R Bioconductor package that provides tools for testing GO terms while accounting for the topology of the GO graph. Different test statistics and different methods for eliminating local similarities and dependencies between GO terms can be implemented and applied. I find [THIS](https://github.com/lyijin/topGO_pipeline/tree/master?tab=readme-ov-file) pipeline with ready-to-use scripts but I never tr it. 

- Another handy tool to summarize and visualize the produced long lists of Gene Ontology terms is [REVIGO](http://revigo.irb.hr/). 

> **Exercise:** summarize the top Molecular Function (MF) Gene Ontology terms with fdr_bh values ```0.0``` produced from goatools using REVIGO

<details>
<summary>Hint</summary>

````bash
grep 'MF' file.tsv | cut -f1,10|grep -w '0.0'
````
</details>

# Phylogenetic Analysis
This session is inferred from my methodology [CHAPTER](https://link.springer.com/protocol/10.1007/978-1-0716-2429-6_1)

For a robust phylogenetic analysis, more sequences standing for a wide range of taxonomic groups with a balanced number of sequences from each group are recommended practices. In this chapter and for an easier presentation, we will use only the predicted homologs from the last step to compute the phylogeny analysis. Moreover, we will present two strategies of computing
the phylogeny as follows.


## Phylogenomic tree
Sometimes, it is called species tree 

Species tree would usefully resolve any ambiguities within evolutionary relationships [6]. There are two approaches to infer a
species tree: (1) the aligned genes can be concatenated into a supermatrix, which is analyzed to produce the species tree. A supermatrix
can be generated, in the case of genes with one identified homolog
in all studied species. (2) a separate gene tree based on each gene
alignment that can be inferred and the different trees can then be
coalesced to produce the species tree, known as the super-tree
approach [6]. A coalescence phylogenetic tree can be generated if
multiple homologs (paralogs) were identified in one or more species, which is the case in our example.
Alignment concatenation can be done using various software or
online tools such as T-coffee server (Combine) (http://tcoffee.crg.
cat/apps/tcoffee/do:combine). While, we will use ASTRAL-III
tool (https://github.com/smirarab/ASTRAL/tree/MP) for estimating a super “coalescence” tree given a set of gene trees.
ASTRAL is statistically consistent under the multispecies coalescent
model [35]. We can compute coalescence phylogenetic tree from
the ML trees of the genes “rbcL and matK” using the following
command.

https://github.com/jamiemcg/BUSCO_phylogenomics

https://github.com/niconm89/BUSCO2Tree

https://buscophylo.inra.org.ma/

https://gitlab.com/ezlab/busco_usecases

## Gene tree

Maximum Likelihood (ML) and Bayesian Inference (BI) are the
most accurate and recommended algorithms for phylogenetic analysis [33]. We chose IQ-TREE and PhyloBayes software for phylogenetic analysis using ML and BI methods respectively. These
software identify and automatically remove genes or taxa that
show compositional bias from the analysis [6, 34].
Phylogenetic analysis for each gene (rbcL and matK) can be
computed separately using the edited trimmed-alignment file
“rbcl_final.fasta” with ML and BI methods respectively with the
following commands.

