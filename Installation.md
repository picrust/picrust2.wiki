Please note that the full PICRUSt2 pipeline requires more computing resources than the PICRUSt1 metagenome prediction steps! **You will need at least 20 GB of RAM** and the running time may be several hours depending on how many CPUs you can dedicate (and how many samples and sequences are input).  

**The PICRUSt2 beta version only works on Linux systems** due to the placement tool requirements - you will run into issues installing the pre-requisite placement tools on Mac OS X and Windows.

### Pre-requisites (see the [pre-requisite install instructions](https://github.com/picrust/picrust2/wiki/Pre-requisite-installations).)
* [EPA-NG](https://github.com/Pbdas/epa-ng#build-instructions)
* [GAPPA](https://github.com/lczech/gappa)
* [conda](https://conda.io/docs/index.html)

The binaries named *exactly* ```epa-ng```, and ```gappa``` are assumed to be in your $PATH. The source code for these three tools is packaged with the PICRUSt2 repo in ```placement_tools/```. **Please note that both EPA-NG and GAPPA are under rapid development and different versions than what are found in ```placement_tools/``` may be incompatible with PICRUSt2.**  

[PaPaRa](https://sco.h-its.org/exelixis/web/software/papara/index.html) is also in the ```placement_tools/``` folder and is an **optional** alternative approach to [HMMALIGN](http://hmmer.org/). Note that using HMMALIGN is the default tool to use and will be installed automatically with the below ```conda``` command.

### After installing these pre-requisites, clone the repository.
```
git clone https://github.com/picrust/picrust2.git
cd picrust2/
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