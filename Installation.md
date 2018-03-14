### Pre-requisites:
* [PaPaRa](https://sco.h-its.org/exelixis/web/software/papara/index.html)
* [epa-ng](https://github.com/Pbdas/epa-ng#build-instructions)
* ```guppy``` from the [pplacer](http://matsen.fhcrc.org/pplacer/) package
* [MinPath version 1.2 as modified for the Human Microbiome Project](http://kronos.pharmacology.dal.ca/public_files/picrust/MinPath12hmp.py)
* [castor R package](https://cran.r-project.org/web/packages/castor/index.html)

The binaries and script named ```papara```, ```epa-ng```, ```guppy```, and ```MinPath12hmp.py``` are assumed to be in your $PATH variable.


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

### Run the tests to verify:
_Note that many more tests will soon be added!_
```
pytest
```