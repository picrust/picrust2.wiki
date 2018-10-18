### Introduction

The basic PICRUSt2 plugin for [QIIME2](https://qiime2.org/) is [available here](https://github.com/gavinmdouglas/q2-picrust2). **This plugin can be integrated with the output files of the default QIIME2 pipelines - i.e. with denoising approaches rather than closed-reference OTU picking.** Currently installing this plugin is a little cumbersome (skip to the [install instructions](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial#q2-picrust2-install-instructions)), but this will be resolved soon when PICRUSt2 is available to install using bioconda.

### Running details

The full PICRUSt2 pipeline is **much more computationally and memory-intensive** than the metagenome prediction steps run in PICRUSt1 (which is what most users will be familiar with), since predictions are no longer pre-calculated for a particular 16S rRNA gene database. Instead, the genome prediction steps are run for every dataset.

There are two pipelines for running PICRUSt2 in q2-picrust2:
1. Modified pipeline that reads in placed sequences from another tool (e.g. ```q2-fragment-insertion```).
2. Default pipeline that involves running sequence placement with EPA-NG.

**The tutorial and instructions below will focus on the first approach and will demonstrate how ASVs placed with ```q2-fragment-insertion``` can be used as input to the q2-picrust2 plugin.** We'll focus on this pipeline since EPA-NG is currently only available for Linux systems and increases the memory requirements, whereas by using the ```q2-fragment-insertion``` pipeline data can be run on a Mac laptop. However, if you would like to use the EPA-NG/GAPPA steps then you can use the ```full-pipeline``` command of the plugin as long as you install the pre-requisites as described in the official PICRUSt2 installation instructions. 

### q2-picrust2 Install Instructions

These installation instructions will become more streamlined over time when the q2-picrust2 plugin and PICRUSt2 itself are available on an online conda repository.

1. These instructions will assume you have a conda environment named ```qiime2-2018.8``` installed, which was the most recent version when this tutorial was written. **Activate this environment**:
```
source activate qiime2-2018.8
```

2. Install ```q2-fragment-insertion``` if you have not already (see https://github.com/biocore/q2-fragment-insertion if you run into issues):
```
conda install -c anaconda -c defaults -c conda-forge -c bioconda -c https://conda.anaconda.org/biocore q2-fragment-insertion
qiime dev refresh-cache
```

3. **Download and install PICRUSt2**:
```
wget https://github.com/picrust/picrust2/releases/download/v2.0.3-b/picrust2-2.0.3-b.zip
unzip picrust2-2.0.3-b.zip
cd picrust2-2.0.3-b
conda-env update -n qiime2-2018.8 -f picrust2-env.yaml
pip install --editable .
```

4. **Test the installation** (only run the below tests if EPA-NG and GAPPA are not installed):
```
pytest tests/test_hsp.py tests/test_metagenome_pipeline.py tests/test_run_minpath.py tests/test_util.py
```

5. **Download the q2-picrust2 plugin GitHub Repo and install.**
```
cd ..
git clone https://github.com/gavinmdouglas/q2-picrust2.git
cd q2-picrust2
python setup.py install
qiime dev refresh-cache
cd ..
```

### q2-picrust2 Running Example

You can see a description of the PICRUSt2 command by running:
```
qiime picrust2 custom-tree-pipeline --help
```
The required inputs are ```--i-table``` and ```--i-tree```, which need to correspond to QIIME2 artifacts of types FeatureTable[Frequency] and Phylogeny[Rooted], respectively. The Feature Table needs to contain the abundances of ASVs (i.e. a BIOM table) and the tree file needs to contain the ASVs placed into the PICRUSt2 reference tree.

We will be using test files from the PICRUSt2 tutorial for this example. You can download these files using the below commands:
```
mkdir q2-picrust2_test

cd q2-picrust2_test

wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/mammal_biom.qza

wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/mammal_seqs.qza

wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/mammal_metadata.tsv
```

These files correspond to the ASV count table, ASV sequences, and metadata for the samples. There are 11 samples and 371 ASVs in total. These samples were collected from the mammalian stool of Arctic wolves, coyotes, beavers, and porcupines, as [previously described](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0189404). 

To place the ASVs we will first run ```q2-fragment-insertion``` against the PICRUSt2 reference multiple-sequence alignment and phylogeny. Note that using this sequence placement approach differs from the default PICRUSt2 pipeline, but is easier to integrate with the QIIME2 framework. Download the reference files and place the study sequences into the tree:
```
wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/reference.fna.qza

wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/reference.tre.qza

qiime fragment-insertion sepp --i-representative-sequences mammal_seqs.qza \
                              --p-threads 1 --i-reference-alignment reference.fna.qza \
                              --i-reference-phylogeny reference.tre.qza \
                              --output-dir tutorial_placed_out
```

Now that we have our placed ASVs we can run ```qiime picrust2 custom-tree-pipeline```. There are many options available for the [standalone PICRUSt2 version]((https://github.com/picrust/picrust2/wiki/Full-pipeline-script)), but currently only selecting the number of threads (```--p-threads```), hidden-state prediction (HSP) method (```--p-hsp-method```), and maximum NSTI value (```--p-max-nsti```) are specified.

The ```--p-max-nsti``` option specifies how distantly placed a sequence needs to be in the reference phylogeny before it is excluded. **The default cut-off is 2.** In human datasets used for testing PICRUSt2 the only ASVs above this default cut-off were 18S sequences erroneously in 16S datasets, which suggests this cut-off is highly lenient. For environmental datasets a higher proportion of ASVs may be thrown out based on this default cut-off (Douglas et al. _In Prep_).

You can run the full PICRUSt2 pipeline with this command (should take ~17 min and 5GB of RAM - this will be much faster if you can set more threads). **Note in this case the ```pic``` the phylogenetic independent contrast hidden-state prediction method is indicated since it is fastest. However, we recommend that in practice users use the ```mp``` method (~40 min on 1 thread in this case).**
```
qiime picrust2 custom-tree-pipeline --i-table mammal_biom.qza \
                                    --i-tree tutorial_placed_out/tree.qza \
                                    --output-dir q2-picrust2_output \
                                    --p-threads 1 --p-hsp-method pic \
                                    --p-max-nsti 2
```

The output artifacts of this command are the red boxes in the flowchart [here](https://github.com/picrust/picrust2/wiki). In addition, MetaCyc pathway coverages will also be output, which could help advanced users interpret the pathway completeness, but will not be used by most users.

These output files in (```q2-picrust2_output```) are:
* ```ec_metagenome.qza``` - EC metagenome predictions (rows are EC numbers and columns are samples).
* ```ko_metagenome.qza``` - KO metagenome predictions (rows are KOs and columns are samples).
* ```pathway_abundance.qza``` - MetaCyc pathway abundance predictions (rows are pathways and columns are samples).
* ```pathway_coverage.qza``` - MetaCyc pathway predicted coverages (rows are pathways and columns are samples).

The artifacts are all of type ```FeatureTable[Frequency]```, which means they can be used with QIIME2 plugins that process and analyze these datatypes.

For instance, you can get a summary of the pathway abundance file with this command, which you can view like any QIIME2 visualization.

```
qiime feature-table summarize --i-table q2-picrust2_output/pathway_abundance.qza --o-visualization q2-picrust2_output/pathway_abundance.qzv
```

You should see a table like this which describes the total pathway abundance per-sample (as well as other useful summaries):


The above metagenome predictions can be integrated into a number of QIIME2 analysis. For instance, you can quickly calculate diversity metrics based on these tables. The minimum sample pathway abundance found above was 239231, so we will rarify to this cut-off when calculating the core diversity metrics:

**TO DO**

```
qiime diversity core-metrics --i-table q2-picrust2_output/pathway_abundance.qza --p-sampling-depth 239231 --m-metadata-file mammal_metadata.tsv --output-dir pathabun_core_metrics_out2 --p-n-jobs 1
```

Take a look at ```pathabun_core_metrics_out/bray_curtis_emperor.qzv``` in the QIIME2 viewer. You should see a ordination plot like this, which shows how the clear difference between this dataset is between carnivores and rodents:

**TO DO***
