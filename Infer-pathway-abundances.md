Pathway abundances are inferred using MinPath (v1.2 modified for human microbiome project), which will identify which set of pathways are likely present based on the presence of requisite gene families. The abundance of each pathway is taken as the harmonic mean of the abundances of gene families in that pathway. Note that this command uses the script ```MinPath/MinPath12hmp.py``` in the ```picrust2``` folder.

Use this command to run MinPath on the outputted predicted gene families to get pathways likely in prokaryotes:
```
run_minpath.py -i OUT_PREFIX.genefamilies.biom \
               -m /path/to/picrust/MinPath/ec2metacyc_picrust_prokaryotic.txt \
               -o Pathway_abundances.tsv \
               --out_dir minpath_working \
```

The input arguments and options to this command are:
* ```-i OUT_PREFIX.genefamilies.biom``` - predicted gene family abundances from ```hsp.py```.
* ```-m MINPATH_MAPFILE``` - path to mapfile of gene families to pathways of interest (these are in the ```MinPath``` folder by default).
* ```-o OUTPUT``` - output table of inferred pathway abundances.
* ```--out_dir``` - optional folder where intermediate files will be written (otherwise the intermediate files will not be kept).