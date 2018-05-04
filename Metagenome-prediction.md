The script ```metagenome_pipeline.py``` reads in the user's study sequences (in BIOM or TSV format), the predicted marker gene abundances, and the predicted gene family abundances (these last two files are output by ```hsp.py```). It will normalize the input sequence abundance table by the predicted number of marker genes. It will then determine the predicted functional profiles per sample (output files will be generated for functional profiles unstratified and stratified by sequence ids [i.e. taxonomic contributors]). Note the output files are tab-delimited even if the input files was in BIOM format.

Below is an example of how this command is run:

```
metagenome_pipeline.py -i study_seqs.biom \
                       -m 16S_predicted_out.txt \
                       -f ec_predicted_out.txt \
                       -p 4 \
                       -o OUTPUT_DIR
```

The input arguments/options are:
* ```-i STUDY.biom``` - BIOM file abundances of study variants across all samples.
* ```-m 16S_predicted_out.txt``` - Output predicted 16S copy numbers (or other marker) for all study sequences.
* ```-f FUNC_PREDICTED.txt``` - Output predicted functional abundances for all study sequences.
* ```-p``` - Number of processes to run in parallel to speed up execution.
* ```-o OUTPUT_DIR``` - Output directory.