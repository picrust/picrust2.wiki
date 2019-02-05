PICRUSt2 wraps [HMMER](http://hmmer.org/) to place study sequences into a reference multiple-sequence alignment and then places these sequences into the reference phylogeny with [EPA-NG](https://github.com/Pbdas/epa-ng#build-instructions). **The "study sequences" referred to will be the representative OTUs and/or ASVs under the typical workflow.** The tool [GAPPA](https://github.com/lczech/gappa) is used to convert the resulting ```.jplace``` object into newick format.

**Note that your input study sequences need to be on the positive strand!**

```place_seqs.py``` can be run with this command:

```
place_seqs.py -s study_seqs.fna -o placed_seqs.tre --threads 11 --intermediate placement_working
```

The script takes these arguments/options:

* ```-s FASTA```: your study sequences (i.e. FASTA of amplicon sequence variants or operational taxonomic units)
* ```--ref_dir DIRECTORY```: Argument specifying non-default reference files to use for sequence placement. There are four expected files in this directory (see below).
* ```-t TREEFILE```: reference tree to use. which is made from the specified reference multiple-sequence alignment (default: default_files/prokaryotic/reference.tre).
* ```-o TREEFILE```: Output tree with placed study sequences.
* ```--threads INT```: Number of threads to use.
* ```--intermediate```: Option to specify a folder where intermediate files will be written (otherwise they will not be kept).
* ```--print_cmds```: Option to specify that wrapped commands will be printed to screen (useful for troubleshooting!).

### Using Custom Reference Files

To use custom reference files you need to specify a directory with ```--ref_dir``` that contains:
1. A multiple-sequence alignment (with the extension .fna or .fasta and can optionally be gzipped)
1. A tree in newick format (extension .tre)
1. A hidden-markov model of the multiple-sequence alignment (extension .hmm)
1. A modelfile output by RaXmL specifying the best parameters for the tree (extension .model)

**Note that the prefix of these files needs to be the same as the specified folder name**. For instance, the default reference files (prokaryotic 16S rRNA gene alignment) are in ```picrust2/default_files/prokaryotic/pro_ref``` and they all have the prefix "pro_ref":
```
pro_ref.fna.gz
pro_ref.hmm
pro_ref.model
pro_ref.tre
```

If you do not have a model file you can create one by following [these instructions](https://github.com/Pbdas/epa-ng#setting-the-model-parameters). You can create an HMM of your alignment with ```hmmbuild```.