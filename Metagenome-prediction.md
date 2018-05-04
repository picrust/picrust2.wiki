The script ```metagenome_pipeline.py``` reads in the user's study sequences (in BIOM or TSV format), the predicted marker gene abundances, and the predicted gene family abundances (these last two files are output by ```hsp.py```). Below is an example of how this command is run:

```
metagenome_pipeline.py -i study_seqs.biom -c 16S_predicted_out.txt -f ec_predicted_out.txt --tsv -o OUT_PREFIX
```

The input arguments/options are:
* ```-i STUDY.biom``` - BIOM file abundances of study variants across all samples.
* ```-c 16S_predicted_out.txt``` - Output predicted 16S copy numbers for all study sequences.
* ```-f FUNC_PREDICTED.txt``` - Output predicted functional abundances for all study sequences.
* ```--tsv``` - Output in TSV format as well.
* ```-o OUT_PREFIX``` - Prefix for output files.