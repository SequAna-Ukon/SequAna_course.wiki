# Homology exploration
### [OrthoFinder](https://github.com/davidemms/OrthoFinder)

OrthoFinder is a fast and comprehensive platform for comparative genomics. It finds orthogroups and orthologs, infers rooted gene trees for all orthogroups, and identifies all gene duplication events in those gene trees. It also infers a rooted species tree for the species being analysed and maps the gene duplication events from the gene trees to branches in the species tree. OrthoFinder also provides comprehensive statistics for comparative genomic analyses. OrthoFinder is the most popular tool and simple to use and all you need to run it is a set of protein sequence files (one per species) in FASTA format.

### [OrthoMCL](https://orthomcl.org/orthomcl/app/static-content/[OrthoMCL](https://orthomcl.org/orthomcl/app/static-content/OrthoMCL/about.html)/about.html)
Also, a Popular tool but it's hard to setup locally 

### [FastOMA](https://github.com/DessimozLab/FastOMA?tab=readme-ov-file)

The OMA (“Orthologous MAtrix”) project is a method and database for the inference of orthologs among complete genomes.


OMA’s inference algorithm consists of three main phases. First, to infer homologous sequences (sequences of common ancestry), [all-against-all ](https://omabrowser.org/oma/glossary/#g-allall)Smith-Waterman alignments are computed and significant matches are retained. Second, to infer [orthologous pairs ](https://omabrowser.org/oma/glossary/#g-op)(the subset of homologs related by speciation events), mutually closest homologs are identified based on [evolutionary distances ](https://omabrowser.org/oma/glossary/#g-evod), taking into account distance inference uncertainty and the possibility for differential gene losses (for more details, see [Roth et al 2008](http://www.biomedcentral.com/1471-2105/10/220)). Third, these orthologs are clustered in two different ways, which are useful for different purposes:

We identify cliques of orthologous pairs ([“OMA groups” ](https://omabrowser.org/oma/glossary/#g-og)), which are useful as [marker genes ](https://omabrowser.org/oma/glossary/#g-markerg)for phylogenetic reconstruction and tend to be very specific;
We identify [hierarchical orthologous groups ](https://omabrowser.org/oma/glossary/#g-hog)(“HOGs”), groups of genes defined for particular [taxonomic ranges ](https://omabrowser.org/oma/glossary/#g-taxr)and identify all genes that have descended from a common ancestral gene in that taxonomic range.


nextflow run ../software/FastOMA/FastOMA.nf -resume -profile docker --input_folder in_folder --omamer_db Metazoa-v2.0.0.h5 --output_folder Aip_OMA

# Functional Enrichment Analysis
Go a tool
http://[ontologizer.de](http://ontologizer.de/)/
https://github.com/lyijin/topGO_pipeline/blob/master/topGO_output/tx_vs_prot/summary_cc7_prot_diff.txt
http://revigo.irb.hr/

# Comparative Genomics
Orthovein3 https://orthovenn3.bioinfotoolkits.net/home
funnanotate


# Phylogenetic Analysis
https://github.com/jamiemcg/BUSCO_phylogenomics
https://buscophylo.inra.org.ma/
https://github.com/niconm89/BUSCO2Tree