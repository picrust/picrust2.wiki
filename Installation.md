The PICRUSt2 beta version only works on Linux systems (but see QIIME2 plugin below) due to the placement tool requirements - you will run into issues installing the pre-requisite placement tools on Mac OS X and Windows.

The caveat is that there is **now a QIIME2 plugin available which implements the default PICRUSt2 pipeline with an alternative ASV placement pipeline.** There are fewer options currently available for this plugin, but it is easier to run and install (in particular there are lower memory requirements and it will run on Mac laptops). A tutorial on this QIIME2 plugin is available [here](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial) and the alternative installation instructions for use of PICRUSt2 with this plugin are [here](https://library.qiime2.org/plugins/q2-picrust2/13/).

Please note that running the full PICRUSt2 pipeline (with stratified output tables) requires more computing resources than the PICRUSt1 metagenome prediction steps! You will need at least 20 GB of RAM to generate stratified output tables and the running time may be several hours depending on how many CPUs you can dedicate (and how many samples and sequences are input).

### Pre-requisites (see the [pre-requisite install instructions](https://github.com/picrust/picrust2/wiki/Pre-requisite-installations).)
* [EPA-NG](https://github.com/Pbdas/epa-ng#build-instructions)
* [GAPPA](https://github.com/lczech/gappa)
* [conda](https://conda.io/docs/index.html)

The binaries named *exactly* ```epa-ng```, and ```gappa``` are assumed to be in your $PATH. The source code for these three tools is packaged with the PICRUSt2 repo in ```placement_tools/```. **Please note that both EPA-NG and GAPPA are under rapid development and different versions than what are found in ```placement_tools/``` may be incompatible with PICRUSt2.**  

[PaPaRa](https://sco.h-its.org/exelixis/web/software/papara/index.html) is also in the ```placement_tools/``` folder and is an **optional** alternative approach to [HMMALIGN](http://hmmer.org/). Note that using HMMALIGN is the default tool to use and will be installed automatically with the below ```conda``` command.

### After installing these pre-requisites, download the source.
```
wget https://github.com/picrust/picrust2/archive/v2.0.3-b.tar.gz
tar xvzf  v2.0.3-b.tar.gz
cd picrust2-2.0.3-b/

```

### Install PICRUSt2 and other dependencies in new conda environment (you will need [conda](https://conda.io/docs/index.html) installed to use these commands).
```
conda env create -f  picrust2-env.yaml
source activate picrust2
pip install --editable .
```

### Run the tests to verify installation:
```
pytest
```