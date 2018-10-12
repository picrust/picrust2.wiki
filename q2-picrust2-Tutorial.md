## This page is currently under construction

[QIIME2](https://qiime2.org/) is a useful platform for conducting microbiome data analysis that allows a number of different tools to be collected in the same repository. Using this platform enables users to keep track of the provenance of their pipelines (i.e. months or years from now you can figure out what exact tools and options were used to produce a file!) and use a number of different tools in the same framework.

Tools used in QIIME2 are developed as plugins, which can be easily added into the framework. There is currently a basic PICRUSt2 plugin for QIIME2 [available here](https://github.com/gavinmdouglas/q2-picrust2). Currently installing this plugin is a little cumbersome (skip to the bottom for [install instructions](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial#q2-picrust2-install-instructions)), but this will be resolved soon when PICRUSt2 is available to install using bioconda.

Please note that the full PICRUSt2 pipeline is **much more computationally and memory-intensive** than the metagenome prediction steps run in PICRUSt1 (which is what most users will be familiar with). **You will need at least 32 GB of RAM** and the running time may be several hours depending on how many CPUs you can dedicate. In addition, PICRUSt2 is currently **only available for Linux systems**.

### q2-picrust2 Install Instructions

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