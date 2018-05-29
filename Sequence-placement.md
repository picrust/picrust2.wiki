PICRUSt2 wraps [PaPaRa](https://sco.h-its.org/exelixis/web/software/papara/index.html) to place study sequences into a reference multiple-sequence alignment and then places these sequences into the reference phylogeny with [epa-ng](https://github.com/Pbdas/epa-ng#build-instructions). **The "study sequences" referred to will be the representative OTUs and/or ASVs under the typical workflow.** The tool [gappa](https://github.com/lczech/gappa) is used to convert the resulting ```.jplace``` object into newick format. All three of these programs are pre-requisites before using the ```place_seqs.py``` script. **Note that your input study sequences need to be on the positive strand!**

```place_seqs.py``` can be run with this command:

```
place_seqs.py -s STUDY_SEQs.fna -o OUTPUT.tre --threads 10 --intermediate placement_working
```

The script takes these arguments/options:

* ```-s FASTA```: your study sequences (i.e. FASTA of amplicon sequence variants or operational taxonomic units)
* ```-r FASTA```: reference multiple-sequence alignment to place study sequences (default: picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.fna).
* ```-t TREEFILE```: reference tree to use. which is made from the specified reference multiple-sequence alignment (default: picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.tree).
* ```-o TREEFILE```: Output tree with placed study sequences.
* ```--threads INT```: Number of threads to use.
* ```--intermediate```: Option to specify a folder where intermediate files will be written (otherwise they will not be kept).
* ```--print_cmds```: Option to specify that wrapped commands will be printed to screen (useful for troubleshooting!).
