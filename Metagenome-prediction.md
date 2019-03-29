The script ```metagenome_pipeline.py``` reads in a sequence abundance table (the abundances of OTUs or ASVs in BIOM, TSV, or mothur shared file format), the predicted marker gene abundances, and the predicted gene family abundances (these last two files are output by ```hsp.py```). The sequence abundances should be in read counts and not relative abundances. It will normalize the input sequence abundance table by the predicted number of marker genes. It will then determine the predicted functional profiles per sample. Output stratified by sequence ids (i.e. taxonomic contributors) will also be output if the ```--strat_out``` option is used. Also, rare ASVs can be collapsed into the same category in the stratified output table based on the ```--min_reads``` and ```--min_samples``` options. Note the output files are tab-delimited even if the input files was in BIOM format. The normalized sequence abundance table and the weighted nearest-sequenced taxon index values per-sample will also be output to the output directory as separate files. You may not want to use the ```--strat_out``` option if you have many input ASVs (e.g. >1000) since this step can take up a lot of memory.

Below are examples of how this command is run to get metagenome predictions for EC numbers and KEGG orthologs (KOs):

```
metagenome_pipeline.py -i study_seqs.biom \
                       -m 16S_predicted.tsv \
                       -f EC_predicted.tsv \
                       -p 1 \
                       -o EC_metagenome_out


metagenome_pipeline.py -i study_seqs.biom \
                       -m 16S_predicted.tsv \
                       -f KO_predicted.tsv \
                       -p 1 \
                       -o KO_metagenome_out
```

The input arguments/options are:
* ```-i STUDY.biom``` - Tab-delimited table, BIOM, or mothur shared file containing counts of study variants across all samples.
* ```-m MARKER_PREDICTED.tsv``` - Output predicted 16S copy numbers (or other marker) for all study sequences.
* ```-f FUNC_PREDICTED.tsv``` - Output predicted functional abundances for all study sequences.
* ```-p INT``` - Number of processes to run in parallel to speed up execution. Default: 1.
* ```--max_nsti INT``` - Max NSTI values per study sequence (sequences with values above this cut-off will be removed). Default: 2.
* ```--strat_out``` - Flag to indicate that stratified output should also be generated.
* ```min_reads INT``` - Min number of reads an ASV must have to NOT be collapsed into "RARE" category. Default: 1.
* ```min_samples INT``` - Min number of samples an ASV must be in to NOT be collapsed into "RARE" category. Default: 1.
* ```-o metagenome_out``` - Output directory.