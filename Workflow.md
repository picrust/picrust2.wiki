_Below is a brief overview of the PICRUSt2 workflow, which includes example commands for processing 16S sequencing data and getting E.C. number abundances. See the side-bar for more details on individual commands. This workflow is still being developed and will be improved and updated soon!_

### **1. Place study sequences into reference phylogeny ([more details](https://github.com/picrust/picrust2/wiki/Sequence-placement))**
```
place_seqs.py -r picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.fna -s STUDY_SEQs.fna \
-t picrust2/precalculated/prokaryotic/img_centroid_16S_aligned.tree -o OUTPUT.tre --threads 10 \
--print_cmds --keep_tmp
```