© 2025 Abdoallah Sharaf

# Nextflow!
Let's be honest, running fastp once on each of the samples is super annoying. I guess we could generate a bash script to do it for us, but that would be pretty complicated and it would likely run in parallel, and we'd still have to manually take care of the directory structures for the results, and keep track of which versions of the software we used etc. etc. etc. And this was just for one bioinformatic tool! A typical pipeline may have upwards of 10 tools used in sequence, with the outputs combined in certain ways.

What if I told you there was a better way?!

There is! It's called [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html).

## Running Nextflow script(needs to edit)


> **Exercise**: Install Nextflow and I have written [this](https://github.com/SequAna-Ukon/VTK2023/blob/main/bostrom/bostrom.nf) Nextflow script and its [config file](https://github.com/SequAna-Ukon/VTK2023/blob/main/bostrom/nextflow.config) that will do preprocessing step using fastp. Run it and try to edit it in a way that it can perform the indexing step as well. What do you think? If you were to continue with bioinformatics, would you invest the time to learn Nextflow. What are some of the other benefits of working with Nextflow?

- You can run the nextflow script using:

````bash
nextflow run bostrom.nf
````

- Double check the other nextflow commands such as ````clean````, ````list```` and options such as ````-bg```` , ````-config```` and ````-resume````

### nextflow Direct Acyclic Graph (DAG)

Nextflow can implicitly modeled by a direct acyclic graph (DAG). You can generate a DAG without having to run your pipeline script by using the ````-with-dag```` flag. It creates a file containing a DOT format representation of the DAG. Graphviz can render the resulting ````.dot```` file.

> **Exercise**: Install Graphviz tool and generate the DAG of your developed/edited bostrom.nf script.

````bash

nextflow run bostrom.nf -preview -with-dag bostrom.dot --outdir bostrom_DAG
dot -Tpng -o bostrom_dag.png bostrom.dot
````


# nf-core (needs to fix fitting genome example)

If you are not generally excited by Nextflow or programming, then the good news is that it will still be working with Nexflow by using the developed pipelines at [nf-core](https://nf-co.re/). nf-core is a community effort to collect a curated set of analysis pipelines built using Nextflow. It provides highly automated and optimized pipelines that guarantee the reproducibility of results for their users. Single users profit from portable, documented, and easy-to-use workflows

Sure, not all analysis pipelines are available, but the good news is that bulk RNASeq is available, which can be used for our data. Then, let's take a look at it. 

> **Exercise**: You will find that there is considerable documentation on nf-core [here](https://nf-co.re/docs/usage/introduction). Also, please read carefully documentation of the nf-core [rnaseq pipeline](https://nf-co.re/rnaseq/3.17.0/)

i believe that after reading the pipeline documentation, you can run it by yourself but here i will brief some hands-out

Let's start from the very beginning using nf-core. We can use a pipeline line called [fetching](https://nf-co.re/fetchngs/1.10.0) to download the raw data from GeneBank. One advantage of using this pipeline is that it will prepare the metadata file for us after activating the falg ````--nf_core_pipeline rnaseq````


````bash
nextflow run nf-core/fetchngs  -profile mamba --input ids.csv --nf_core_pipeline rnaseq  --outdir raw_reads
````

- Did you notice that we can use the conda package management system by using the flag ````-profile mamba````, which is another advantage of using Nextflow. 

> **Exercise** Try to download the Hela raw reads from the Böstrom et al. 2017 study using the fetching pipeline. You can use the list of accession numbers that I prepared: ````ids.csv. Feel free to prepare your own file according to the documentation.

- Anyway, I already downloaded the required data for the next task on the server. So if run the nf-core/fetchngs on your directory, make sure to clean all images ````nextflow clean -f```` and remove ````work```` and ````raw_reads```` directories before running the following nexflow tasks, to save the limited space.

````bash
nextflow run nf-core/rnaseq -r 3.17.0 -profile [singularity/docker/mamba] --input /home/bio16100/bostrom/Reference/raw_reads/samplesheet/samplesheet.csv --outdir bostrom_nfcore --genome GRCh38 --trimmer fastp --pseudo_aligner kallisto --kallisto_quant_fraglen 200 --kallisto_quant_fraglen_sd 30 --skip_alignment
````
- This command will produce massive intermediate files, so running on your laptop may not be possible. Still, this example may be challenging to do on a laptop, so I already set and tested it and placed the results ````/home/bio16100/bostrom/bostrom_nfcore/```` on SequAna's server.


> **Exercise**: While we wait let's try to generate the DAG graph for ````nf-core/fetchngs```` and ````nf-core/rnaseq```` pipelines.