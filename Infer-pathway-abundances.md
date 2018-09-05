Pathway abundances are inferred using MinPath (v1.2 modified for human microbiome project), which will identify which set of pathways are likely present based on the presence of requisite gene families. Pathway abundances and coverages are calculated using the same approach as [HUMAnN2](http://huttenhower.sph.harvard.edu/humann2) and a structured or unstructured pathway mapfile can be input (the mapfile is structured by default). Note that this command uses the script ```MinPath/MinPath12hmp.py``` in the ```picrust2``` folder. Input gene family abundances can be stratified or unstratified by contributing organisms; however, stratified pathway abundances will only be written if the input gene families are in stratified format. Note that stratified abundances refer to how much each predicted genome is contributing to the community pathway abundances (not the predicted level of that pathway within that organism alone!).

There are two default mapfiles used by this script. These files are specified by default so you do not need to write them out yourself! However, it is useful to understand what this script does by default. First E.C. numbers are regrouped to MetaCyc RXNs using this mapfile: ```default_files/pathway_mapfiles/ec_level4_to_metacyc_rxn.tsv```. These MetaCyc RXNs can then be used to infer MetaCyc pathway abundances and coverages using this mapfile: ```default_files/pathway_mapfiles/metacyc_path2rxn_struc_filt_pro.txt```. 

Use this command to run MinPath on the outputted predicted gene families to get unstratified pathway abundances and coverages (of pathways found in prokaryotes):
```
run_minpath.py -i EC_metagenome_out/pred_metagenome_unstrat.tsv \
               -o pathways_out \
               --intermediate minpath_working \
               -p 10
```

The input arguments and options to this command are:
* ```-i metagenome_out/pred_metagenome_strat.tsv``` - Stratified or unstratified output of ```metagenome_pipeline.py```
* ```-m MINPATH_MAPFILE``` - path to mapfile of gene families to pathways of interest (default: ```default_files/pathway_mapfiles/metacyc_path2rxn_struc_filt_pro.txt```).
* ```-o pathway_out``` - Output folder to write final pathway abundance tables.
* ```--intermediate``` - Optional folder where intermediate files will be written (otherwise the intermediate files will not be kept).
* ```--no_gap_fill``` - Turn of gap-filling (which boosts the lowest reaction abundance in a pathway by default).
* ```--no_regroup``` - Turn off re-grouping to reactions: this is necessary if the gene families you are inputting can be directly related to pathways.
* ```--regroup_map``` - Mapfile to use for regrouping input gene family abundances to reactions (default: ```default_files/pathway_mapfiles/ec_level4_to_metacyc_rxn.tsv```)
* ```--per_sequence_contrib``` - Option to specify that stratified abundances and coverages should be reported in terms of the contribution by each predicted genome rather than how much each genome is contributing to the overall community abundance. In other words, MinPath will be run on the reaction abundances within each individual predicted genome. This greatly increases run-time! Stratified coverages will only be reported when this option is used.
* ```-p INT``` - Number of processes to use.