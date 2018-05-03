### Pre-requisites:
* [PaPaRa](https://sco.h-its.org/exelixis/web/software/papara/index.html)
* [epa-ng](https://github.com/Pbdas/epa-ng#build-instructions)
* [gappa](https://github.com/lczech/gappa)

The binaries named ```papara```, ```epa-ng```, and ```gappa``` are assumed to be in your $PATH.

### Clone repository
```
git clone git@github.com:<your-username>/picrust2.git
cd picrust2/
```

### Decompress precalculated files.
```
gunzip precalculated/prokaryotic/*gz
```

### Install PICRUSt2 and other dependencies in new conda environment.
```
conda env create -f dev-environment.yml
source activate picrust2-dev
pip install --editable .
```

### Run the tests to verify installation:
```
pytest
```