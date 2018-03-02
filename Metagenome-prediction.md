Currently metagenome prediction is run the same as in PICRUSt1 ([see here](https://picrust.github.io/picrust/tutorials/metagenome_prediction.html)). However, the wrapper script ```metagenome_pipeline.py``` makes this process slightly more straight-forward by running ```normalize_by_copy_number.py``` and ```predict_metagenomes.py``` automatically and converting the output BIOM tables to TSV format if the ```--tsv``` option is set. An example command is below:

```
metagenome_pipeline.py -i study_seqs.biom -c 16S_predicted_out.txt -f ec_predicted_out.txt --tsv -o OUT_PREFIX
```

The input arguments/options are:
* ```-i STUDY.biom``` - BIOM file abundances of study variants across all samples.
* ```-c 16S_predicted_out.txt``` - Output predicted 16S copy numbers for all study sequences.
* ```-f FUNC_PREDICTED.txt``` - Output predicted functional abundances for all study sequences.
* ```--tsv``` - Output in TSV format as well.
* ```-o OUT_PREFIX``` - Prefix for output files.