The PICRUSt2 beta version is available as a standalone version (which currently has limited functionality) or as a QIIME2 plugin. Both versions will work on Linux and Mac OS X. To use this program on Windows you would first need to install a Linux emulator.

Please note that placing ASVs with the default pipeline and generating stratified output tables with the PICRUSt2 pipeline (predictions broken down by contributing sequences) requires more computing resources than the PICRUSt1 metagenome prediction steps. You will need **at least 16 GB of RAM** and the running time may be several hours depending on how many CPUs you can dedicate (and how many samples and sequences are input).

Note that there are fewer options currently available for the QIIME2 plugin, but there are lower memory requirements if a non-default method is used for placing ASVs into a reference tree (which is described in the tutorial). A tutorial on this QIIME2 plugin is available [here](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial) and the alternative installation instructions for installation and use of PICRUSt2 with this plugin are [here](https://library.qiime2.org/plugins/q2-picrust2/13/).

You can install PICRUSt2 either with conda or from source, which are both shown below. Note that both approaches require that you first install [conda](https://conda.io/docs/index.html).

### Install from bioconda

Create a new environment with PICRUSt2 installed and activate the environment. If you receive an error about the default reference files missing when you try to run the program you will need to install from source instead.
```
conda create -n picrust2 -c bioconda -c conda-forge picrust2=2.4.2 -y
```
**Note**: The conda install takes quite a while to "solve". Please be patient and the process should complete within a few minutes. If it seems to be taking longer, which is a recurrent problem with many conda environments (especially when there are many environments / packages already installed on a system), then you may want to try out the [mamba](https://github.com/mamba-org/mamba) package, which is a reimplementation of conda in C++ (to do so you would just need to replace the first `conda` in the install commands with `mamba`, after following the mamba install instructions).

After installation you need to activate the conda environment:

```
conda activate picrust2
```

### Install from source

Download the source tarball, untar, and move into directory. You can check that you are downloading the latest release here: https://github.com/picrust/picrust2/releases
```
wget https://github.com/picrust/picrust2/archive/v2.4.2.tar.gz
tar xvzf  v2.4.2.tar.gz
cd picrust2-2.4.2/
```

Create and activate the environment (with requirements) and then install PICRUSt2 with pip.
```
conda env create -f  picrust2-env.yaml
conda activate picrust2
pip install --editable .
```

Run the tests to verify the installation (note that this wont work if you followed the bioconda install instructions):
```
pytest
```