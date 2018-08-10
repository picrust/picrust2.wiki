Pathway abundances are inferred using MinPath (v1.2 modified for human microbiome project), which will identify which set of pathways are likely present based on the presence of requisite gene families. The abundance of each pathway is taken as the harmonic mean of the abundances of gene families in that pathway. Note that this command uses the script ```MinPath/MinPath12hmp.py``` in the ```picrust2``` folder. Input gene family abundances can be stratified or unstratified by contributing organisms; however, stratified pathway abundances will only be written if the input gene families are in stratified format.

Use this command to run MinPath on the outputted predicted gene families to get pathways likely found in prokaryotes:
```
run_minpath.py -i metagenome_out/pred_metagenome_unstrat.tsv \
               -m /path/to/picrust/MinPath/ec2metacyc_picrust_prokaryotic.txt \
               -o pathway_out \
               --intermediate minpath_working \
               -p 4
```

The input arguments and options to this command are:
* ```-i metagenome_out/pred_metagenome_strat.tsv``` - Stratified or unstratified output of ```metagenome_pipeline.py```
* ```-m MINPATH_MAPFILE``` - path to mapfile of gene families to pathways of interest (these are in the ```MinPath``` folder by default).
* ```-o pathway_out``` - Output folder to write final pathway abundance tables.
* ```--intermediate``` - Optional folder where intermediate files will be written (otherwise the intermediate files will not be kept).
* ```-p INT``` - Number of processes to use.