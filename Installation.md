Please note that PICRUSt2 requires more computing resources than PICRUSt1! **You will need at least 16 GB of RAM** and you the running time may be several hours depending on how many CPUs you can dedicate (and how many samples and sequences are input).  

**The PICRUSt2 beta version only works on Linux systems** due to the placement tool requirements - you will run into issues installing the pre-requisite placement tools on Mac OS X and Windows.

### Pre-requisites:
* [PaPaRa](https://sco.h-its.org/exelixis/web/software/papara/index.html)
* [EPA-NG](https://github.com/Pbdas/epa-ng#build-instructions)
* [GAPPA](https://github.com/lczech/gappa)
* [conda](https://conda.io/docs/index.html)

The binaries named *exactly* ```papara```, ```epa-ng```, and ```gappa``` are assumed to be in your $PATH. The source code for these three tools is packaged with the PICRUSt2 repo in ```placement_tools/```. **Please note that both EPA-NG and GAPPA are under rapid development and different versions than what are found in ```placement_tools/``` may be incompatible with PICRUSt2.** You can follow [Pre-requisite installations](https://github.com/picrust/picrust2/wiki/Pre-requisite-installations).

### Clone repository
```
git clone https://github.com/picrust/picrust2.git
cd picrust2/
```

### Install PICRUSt2 and other dependencies in new conda environment (you will need [conda](https://conda.io/docs/index.html) installed to use these commands).
```
conda env create -f dev-environment.yml
source activate picrust2-dev
pip install --editable .
```

### Run the tests to verify installation:
```
pytest
```