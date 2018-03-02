PICRUSt2 wraps the [castor R package](https://cran.r-project.org/web/packages/castor/index.html) to run hidden-state prediction (hsp) to predict gene family abundances. 

Hidden-state prediction for 16S copy number and E.C. numbers can be run with these commands:

```
hsp.py -i precalculated/prokaryotic/16S_counts_mean_round.txt -t OUTPUT.tre -m mp -o 16S_predicted_out.txt -p 10

hsp.py -i precalculated/prokaryotic/ec_counts_mean_round.txt -t OUTPUT.tre -m mp -o ec_predicted_out.txt -p 10
```

The above inputs are:
* ```-i COUNT TABLE```: Pre-calculated count table for gene families of interest.
* ```-t TREEFILE```: Newick tree with study sequences placed amongst reference sequences.
* ```-m METHOD```: Hidden-state prediction method to use, which needs to be one of: maximum parsimony (```mp```), empirical probabilities (```emp_prob```), Markov model (```mk_model```), subtree averaging (```subtree_average```), phylogenetic independent contrast (```pic```), or squared-change parsimony (```scq```).
* ```-o TABLE```: Output table for predicted abundances.
* ```-p INT```: Number of processes to run in parallel. 
