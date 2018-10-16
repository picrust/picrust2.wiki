# This page is currently under construction

### Introduction

There is currently a basic PICRUSt2 plugin for [QIIME2](https://qiime2.org/) [available here](https://github.com/gavinmdouglas/q2-picrust2). **This plugin can be integrated with the output files of the default QIIME2 pipelines - i.e. with denoising approaches rather than closed-reference OTU picking.** Currently installing this plugin is a little cumbersome (skip to the [install instructions](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial#q2-picrust2-install-instructions)), but this will be resolved soon when PICRUSt2 is available to install using bioconda.

### Running details

The full PICRUSt2 pipeline is **much more computationally and memory-intensive** than the metagenome prediction steps run in PICRUSt1 (which is what most users will be familiar with). **You will need at least 20 GB of RAM** and the running time may be several hours depending on how many CPUs you can dedicate and the size of your input dataset.

There are two pipelines for running PICRUSt2 in q2-picrust2:
1. Modified pipeline that reads in placed sequences from another tool (e.g. ```q2-fragment-insertion```).
2. Default pipeline that involves running sequence placement with EPA-NG.

**The tutorial and instructions below will focus on the first approach and will demonstrate how ASVs placed with ```q2-fragment-insertion``` can be used as input to the q2-picrust2 plugin.**

In addition, the default PICRUSt2 pipeline is currently **only available for Linux systems** if you want to run the default pipeline. The reason PICRUSt2 is limited to Linux is due to the dependencies required for the phylogenetic placement step. If you want to use a different approach for placing your study ASVs (i.e. with q2-fragment-insertion, which runs SEPP in QIIME2), then you can use the ```custom-tree-pipeline``` q2-picrust2 command (see details below).

The full pipeline is outlined in this flowchart (**Note: if you use ```q2-fragment-insertion``` to place your sequences then this will replace the first steps of the pipeline up to the creation of the newick input tree**):



### q2-picrust2 Install Instructions

These installation instructions will become more streamlined over time when the q2-picrust2 plugin and PICRUSt2 itself are available on an online conda repository.

1. **Install QIIME2**. These instructions will assume you have a conda environment named ```qiime2-2018.8``` installed, which was the most recent version when this tutorial was written. **This environment should be deactivated until specified below.**

2. **Clone the PICRUSt2 GitHub** repository and enter the folder:
```
git clone https://github.com/picrust/picrust2.git
cd picrust2/
```

3. **Manually install the two pre-requisite tools (```EPA-NG``` and ```GAPPA```)** for placing study ASVs into the reference phylogeny, which you can do by [following these instructions](https://github.com/picrust/picrust2/wiki/Pre-requisite-installations).

4. **Install the remaining PICRUSt2 requirements** into the ```qiime2-2018.8``` conda environment.
```
conda-env update -n qiime2-2018.8 -f picrust2-env.yaml
```

5. **Install PICRUSt2 into the QIIME2 conda environment**.
```
source activate qiime2-2018.8
pip install --editable .
```

You can test the installation with this command (running test scripts besides the ones specified here will result in an error unless EPA-NG and GAPPA are installed):
```
pytest tests/test_hsp.py tests/test_metagenome_pipeline.py tests/test_run_minpath.py tests/test_util.py
```

6. **Download the q2-picrust2 plugin GitHub Repo and install.**
```
git clone https://github.com/gavinmdouglas/q2-picrust2.git
cd q2-picrust2
python setup.py install
```

7. Refresh QIIME2 cache and **test that the QIIME2 plugin is available.**
```
qiime dev refresh-cache
qiime picrust2 full-pipeline --help
```

### q2-picrust2 Running Example

You can see a description of the PICRUSt2 command implemented by running:
```
qiime picrust2 custom-tree-pipeline --help
```
The required inputs are ```--i-table``` and ```-i-seq```, which need to correspond to QIIME2 artifacts of types FeatureTable[Frequency] and FeatureData[Sequence], respectively. The Feature Table needs to contain the abundances of ASVs and the sequence object needs to correspond to each of these ASVs (only ASVs overlapping between both of these files will be used for predictions).

Example input files are available as part of the PICRUSt2 repository. These files are currently in BIOM and FASTA format, so the first step will be to import them as QIIME2 artifacts. However, typically users would already have these objects in QIIME2 format as output by the DADA2 or deblur plugins.

Move to the folder containing PICRUSt2 tutorial files:
```
cd picrust2/tutorial/
```

The two files we'll be using are the BIOM table ```tutorial.biom``` and the FASTA of ASV sequences (```tutorial_seqs.fna```).

Import these two files as QIIME2 artifacts:
```
qiime tools import --input-path tutorial.biom --output-path q2_inputs/tutorial.biom.qza --type FeatureTable[Frequency]

qiime tools import --input-path tutorial_seqs.fna --output-path q2_inputs/tutorial_seqs.fna.qza --type FeatureData[Sequence]
```

There are many options available for the [standalone PICRUSt2 version]((https://github.com/picrust/picrust2/wiki/Full-pipeline-script)), but currently only selecting the number of threads (```--p-threads```), hidden-state prediction (HSP) method (```--p-hsp-method```), and maximum NSTI value (```--max_nsti```) are specified.

The ```--max_nsti``` option specifies how distantly placed a sequence needs to be in the reference phylogeny before it is excluded. **The default cut-off is 2.** In human datasets used for testing PICRUSt2 the only ASVs above this default cut-off were 18S sequences erroneously in 16S datasets, which suggests this cut-off is highly lenient. For environmental datasets a higher proportion of ASVs may be thrown out based on this default cut-off (Douglas et al. _In Prep_).

We'll assume you have 8 CPUs available for running this command and we'll use the ```pic``` (phylogenetic independent contrast) HSP method, since it is faster than the default maximum parsimony (```mp```) method. **Note that we recommend users use maximum parsimony for their actual data since it is more accurate.** We'll leave the maximum NSTI cut-off to be 2.

You can run the full PICRUSt2 pipeline with this command (should take 7 minutes and 15 GB of RAM):
```
qiime picrust2 full-pipeline --i-table q2_inputs/tutorial.biom.qza \
                             --i-seq q2_inputs/tutorial_seqs.fna.qza \
                             --output-dir q2-picrust2_output \
                             --p-threads 8 --p-hsp-method pic
```

The output artifacts of this command are the red boxes in the above flowchart. In addition, MetaCyc pathway coverages will also be output, which could help advanced users interpret the pathway completeness, but will not be used by most users.

These output files in (```q2-picrust2_output```) are:
* ```ec_metagenome.qza``` - EC metagenome predictions (rows are EC numbers and columns are samples).
* ```ko_metagenome.qza``` - KO metagenome predictions (rows are KOs and columns are samples).
* ```pathway_abundance.qza``` - MetaCyc pathway abundance predictions (rows are pathways and columns are samples).
* ```pathway_coverage.qza``` - MetaCyc pathway predicted coverages (rows are pathways and columns are samples).

Note that currently only unstratified output files are generated with the QIIME2 plugin. You will need to use the standalone version to get these outputs. The artifacts are all of type ```FeatureTable[Frequency]```, which means they can be used with QIIME2 plugins that process and analyze these datatypes (e.g. filtering, summarizing, visualizing, and running statistical tests!).

To give you an idea of how long actual data takes to run through this pipeline (with 8 threads), a dataset of 3333 ASVs from 22 samples took  13 minutes and 17.5 GB of RAM when using PIC. The same dataset took 18 minutes and 17.5 GB of RAM when using MP as the hidden-state prediction approach.
