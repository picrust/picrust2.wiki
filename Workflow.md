_Below is a brief overview of the PICRUSt2 workflow, which includes example commands for processing 16S sequencing data and getting E.C. number abundances. See the side-bar for more details on individual commands. **This workflow is still being developed and will be improved and updated soon!**_

Note that you can type the option ```-h``` to get a description of each below script. Note that the below command

### 1. Place study sequences into reference phylogeny ([details](https://github.com/picrust/picrust2/wiki/Sequence-placement))
```
place_seqs.py -r picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.fna -s STUDY_SEQs.fna \
-t picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.tree -o OUTPUT.tre --threads 10 \
--print_cmds --keep_tmp
```

### 2. Run hidden-state prediction to get 16S copy numbers _and_ E.C. number abundances per predicted genome ([details](https://github.com/picrust/picrust2/wiki/Hidden-state-prediction))

```
hsp.py -i precalculated/prokaryotic/16S_counts_mean_round.txt -t OUTPUT.tre -m mp -o 16S_predicted_out.txt -p 10

hsp.py -i precalculated/prokaryotic/ec_counts_mean_round.txt -t OUTPUT.tre -m mp -o ec_predicted_out.txt -p 10
```

### 3. Predict gene family abundances in sequencing samples (adjusts gene family abundances by 16S sequence abundance) ([details](https://github.com/picrust/picrust2/wiki/Metagenome-prediction))

```
metagenome_pipeline.py -i study_seqs.biom -c 16S_predicted_out.txt -f ec_predicted_out.txt --tsv -o OUT_PREFIX
```

### 4. Infer pathway abundances ([details](https://github.com/picrust/picrust2/wiki/Infer-pathway-abundances))

```
run_minpath.py -i OUT_PREFIX.genefamilies.biom -m /path/to/MinPath/data/ec2path -o Pathway_abundances.tsv --keep_tmp
```
