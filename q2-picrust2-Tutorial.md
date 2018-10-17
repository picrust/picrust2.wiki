# This page is currently under construction

### Introduction

There is currently a basic PICRUSt2 plugin for [QIIME2](https://qiime2.org/) [available here](https://github.com/gavinmdouglas/q2-picrust2). **This plugin can be integrated with the output files of the default QIIME2 pipelines - i.e. with denoising approaches rather than closed-reference OTU picking.** Currently installing this plugin is a little cumbersome (skip to the [install instructions](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial#q2-picrust2-install-instructions)), but this will be resolved soon when PICRUSt2 is available to install using bioconda.

### Running details

The full PICRUSt2 pipeline is **much more computationally and memory-intensive** than the metagenome prediction steps run in PICRUSt1 (which is what most users will be familiar with), since predictions are no longer pre-calculated for a particular 16S rRNA gene database. Instead, the genome prediction steps are run for every dataset. **You will need at least 20 GB of RAM** and the running time may be several hours depending on how many CPUs you can dedicate and the size of your input dataset.

There are two pipelines for running PICRUSt2 in q2-picrust2:
1. Modified pipeline that reads in placed sequences from another tool (e.g. ```q2-fragment-insertion```).
2. Default pipeline that involves running sequence placement with EPA-NG.

**The tutorial and instructions below will focus on the first approach and will demonstrate how ASVs placed with ```q2-fragment-insertion``` can be used as input to the q2-picrust2 plugin.** We'll focus on this pipeline since EPA-NG is currently only available for Linux systems and increases the memory requirements, whereas by using the ```q2-fragment-insertion``` pipeline data can be run on a Mac laptop. However, if you would like to use the EPA-NG/GAPPA steps then you can use the ```full-pipeline``` command of the plugin and you can check the official PICRUSt2 install instructions for how to install the pre-requisites. 

### q2-picrust2 Install Instructions

These installation instructions will become more streamlined over time when the q2-picrust2 plugin and PICRUSt2 itself are available on an online conda repository.

1. These instructions will assume you have a conda environment named ```qiime2-2018.8``` installed, which was the most recent version when this tutorial was written. **Activate this environment**:
```
source activate qiime2-2018.8
```

2. **Clone the PICRUSt2 GitHub** repository and enter the folder:
```
git clone https://github.com/picrust/picrust2.git
cd picrust2/
```

3. **Install the remaining PICRUSt2 requirements** into the ```qiime2-2018.8``` conda environment.
```
conda-env update -n qiime2-2018.8 -f picrust2-env.yaml
```

5. **Install PICRUSt2**.
```
pip install --editable .
```

6. **Test the installation** (only run the below tests if EPA-NG and GAPPA are not installed):
```
pytest tests/test_hsp.py tests/test_metagenome_pipeline.py tests/test_run_minpath.py tests/test_util.py
```

6. **Download the q2-picrust2 plugin GitHub Repo and install.**
```
git clone https://github.com/gavinmdouglas/q2-picrust2.git
cd q2-picrust2
python setup.py install
```

7. **Refresh QIIME2 cache.**
```
qiime dev refresh-cache
```

Note that you'll also need to follow the instructions for installing ```q2-fragment-insertion``` [here](https://github.com/biocore/q2-fragment-insertion) if you have not already.

### q2-picrust2 Running Example

You can see a description of the PICRUSt2 command by running:
```
qiime picrust2 custom-tree-pipeline --help
```
The required inputs are ```--i-table``` and ```--i-tree```, which need to correspond to QIIME2 artifacts of types FeatureTable[Frequency] and Phylogeny[Rooted], respectively. The Feature Table needs to contain the abundances of ASVs (i.e. a BIOM table) and the tree file needs to contain the ASVs placed into the PICRUSt2 reference tree.

We will be using test files from the PICRUSt2 tutorial for this example. You can download these files using the below commands:
```
wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/tutorial.biom.qza

wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/tutorial_seqs.fna.qza
```

To place the reads we will first run ```q2-fragment-insertion``` against the PICRUSt2 reference multiple-sequence alignment and phylogeny. Download the reference files and place the study sequences into the tree (with 4 cores):
```
wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/reference.fna.qza

wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/reference.tre.qza

qiime fragment-insertion sepp --i-representative-sequences tutorial_seqs.fna.qza \
                              --p-threads 4 --i-reference-alignment reference.fna.qza \
                              --i-reference-phylogeny reference.tre.qza \
                              --output-dir tutorial_placed_out
```

Now that we have our placed ASVs we can run ```qiime picrust2 custom-tree-pipeline```. There are many options available for the [standalone PICRUSt2 version]((https://github.com/picrust/picrust2/wiki/Full-pipeline-script)), but currently only selecting the number of threads (```--p-threads```), hidden-state prediction (HSP) method (```--p-hsp-method```), and maximum NSTI value (```--max_nsti```) are specified.

The ```--max_nsti``` option specifies how distantly placed a sequence needs to be in the reference phylogeny before it is excluded. **The default cut-off is 2.** In human datasets used for testing PICRUSt2 the only ASVs above this default cut-off were 18S sequences erroneously in 16S datasets, which suggests this cut-off is highly lenient. For environmental datasets a higher proportion of ASVs may be thrown out based on this default cut-off (Douglas et al. _In Prep_).

We'll assume you have 4 CPUs available for running this command and we'll use the ```pic``` (phylogenetic independent contrast) HSP method, since it is faster than the default maximum parsimony (```mp```) method. **Note that we recommend users use maximum parsimony for their actual data since it is more accurate.** We'll leave the maximum NSTI cut-off to be 2.

You can run the full PICRUSt2 pipeline with this command :
```
qiime picrust2 custom-tree-pipeline --i-table tutorial.biom.qza \
                                    --i-tree tutorial_placed_out/tree.qza \
                                    --output-dir q2-picrust2_output \
                                    --p-threads 4 --p-hsp-method pic
```

The output artifacts of this command are the red boxes in the flowchart [here](https://github.com/picrust/picrust2/wiki). In addition, MetaCyc pathway coverages will also be output, which could help advanced users interpret the pathway completeness, but will not be used by most users.

These output files in (```q2-picrust2_output```) are:
* ```ec_metagenome.qza``` - EC metagenome predictions (rows are EC numbers and columns are samples).
* ```ko_metagenome.qza``` - KO metagenome predictions (rows are KOs and columns are samples).
* ```pathway_abundance.qza``` - MetaCyc pathway abundance predictions (rows are pathways and columns are samples).
* ```pathway_coverage.qza``` - MetaCyc pathway predicted coverages (rows are pathways and columns are samples).

Note that currently only unstratified output files are generated with the QIIME2 plugin. You will need to use the standalone version to get stratified outputs. The artifacts are all of type ```FeatureTable[Frequency]```, which means they can be used with QIIME2 plugins that process and analyze these datatypes (e.g. filtering, summarizing, visualizing, and running statistical tests).
