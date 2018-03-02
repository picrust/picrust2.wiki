Pathway abundances are inferred using [MinPath v1.4](http://omics.informatics.indiana.edu/MinPath/), which will identify which set of pathways are likely present based on the presence of requisite gene families. The abundance of each pathway is taken as the harmonic mean of the abundances of gene families in that pathway. Note that this command assumes that the script ```MinPath1.4.py``` is in your $PATH variable.

Use this command to run MinPath on the outputted predicted gene families:
```
run_minpath.py -i OUT_PREFIX.genefamilies.biom -m /path/to/MinPath/data/ec2path -o Pathway_abundances.tsv --keep_tmp
```

The input arguments and options to this command are:
* ```-i OUT_PREFIX.genefamilies.biom``` - predicted gene family abundances from ```hsp.py```.
* ```-m MINPATH_MAPFILE``` - path to mapfile of gene families to pathways of interest.
* ```-o OUTPUT``` - output table of inferred pathway abundances.
* ```--keep_tmp``` - Optional flag to keep temporary working directory (useful for troubleshooting!).