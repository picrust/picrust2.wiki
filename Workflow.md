_Below is a brief overview of the PICRUSt2 workflow. This workflow is still being developed and will be improved and updated soon!_

### **1. Place study sequences into reference phylogeny.**

PICRUSt2 wraps [PaPaRa](https://sco.h-its.org/exelixis/web/software/papara/index.html) to place study sequences into a reference multiple-sequence alignment and then places these sequences into the reference phylogeny with [epa-ng](https://github.com/Pbdas/epa-ng#build-instructions). ```guppy``` from the [pplacer](http://matsen.fhcrc.org/pplacer/) package is required to convert the resulting ```.jplace``` object into newick format. All three of these programs are pre-requisites before using the ```place_seqs.py``` script.

```place_seqs.py``` can be run with this command:

```
place_seqs.py -r picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.fna -s STUDY_SEQs.fna -t picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.tree -o OUTPUT.tre --threads 10 --print_cmds --keep_tmp
```

The script takes these arguments/options:

* ```-r picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.fna```: reference multiple-sequence alignment to place study sequences.
* ```-s STUDY_SEQs.fna```: your study sequences (i.e. FASTA of amplicon sequence variants or operational taxonomic units)
* ```-t picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.tree```: reference tree to use (made from specified reference multiple-sequence alignment).
* ```-o OUTPUT.tre```: Output tree with placed study sequences.
* ```--threads 10```: Number of threads to use.
* ```--print_cmds```: Option to specify that wrapped commands will be printed to screen (useful for troubleshooting!).
* ```--keep_tmp```: Option to keep temporary folder (again useful for troubleshooting!).

