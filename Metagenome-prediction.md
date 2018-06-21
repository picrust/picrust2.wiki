The script ```metagenome_pipeline.py``` reads in the user's study sequences (in BIOM or TSV format), the predicted marker gene abundances, and the predicted gene family abundances (these last two files are output by ```hsp.py```). The sequence abundances should be in read counts and not relative abundances. It will normalize the input sequence abundance table by the predicted number of marker genes. It will then determine the predicted functional profiles per sample (output files will be generated for functional profiles unstratified and stratified by sequence ids [i.e. taxonomic contributors]). Note the output files are tab-delimited even if the input files was in BIOM format. The normalized sequence abundance table and the weighted nearest-sequenced taxon index values per-sample will also be outputted to the output directory as separate files.

Below is an example of how this command is run:

```
metagenome_pipeline.py -i study_seqs.biom \
                       -m 16S_predicted.txt \
                       -f EC_predicted.txt \
                       -p 4 \
                       -o OUTPUT_DIR
```

The input arguments/options are:
* ```-i STUDY.biom``` - Tab-delimited table or BIOM file containing counts of study variants across all samples.
* ```-m MARKER_PREDICTED.txt``` - Output predicted 16S copy numbers (or other marker) for all study sequences.
* ```-f FUNC_PREDICTED.txt``` - Output predicted functional abundances for all study sequences.
* ```-p INT``` - Number of processes to run in parallel to speed up execution.
* ```--max_nsti INT``` - Max NSTI values per study sequence (sequences with values above this cut-off will be removed). Default: 2.
* ```-o OUTPUT_DIR``` - Output directory.