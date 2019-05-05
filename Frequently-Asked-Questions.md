# Questions

### General

* [How can I get a breakdown of which ASVs are contributing to specific functions?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#how-can-i-get-a-breakdown-of-which-asvs-are-contributing-to-specific-functions)


### Errors and Warnings
* [How do I troubleshoot this error: Error running this command: hsp.py -i 16S -t /tmp/placed_seqs.tre -p 1 -n -o /tmp/picrust2_out/16S_predicted -m mp](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#how-do-i-troubleshoot-this-error-error-running-this-command-hsppy--i-16s--t-tmpplaced_seqstre--p-1--n--o-tmppicrust2_out16s_predicted--m-mp)

* [Is this message something to worry about: PendingDeprecationWarning: the matrix subclass is not the recommended way to represent matrices or deal with linear algebra](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#is-this-message-something-to-worry-about-pendingdeprecationwarning-the-matrix-subclass-is-not-the-recommended-way-to-represent-matrices-or-deal-with-linear-algebra)

* [Why am I getting a "Permission denied" error when trying to clone the GitHub repository?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#why-am-i-getting-a-permission-denied-error-when-trying-to-clone-the-github-repository)

### Pathway-level inference
* [How can I determine KEGG pathway abundances from the predicted KO abundances?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#how-can-i-determine-kegg-pathway-abundances-from-the-predicted-ko-abundances)

* [How can I run categorize_by_function.py like in PICRUSt1?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#how-can-i-run-categorize_by_functionpy-like-in-picrust1)

* [Why do the stratified pathway abundances not sum to the community-wide abundance when the --per_sequence_contrib option is set?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#why-do-the-stratified-pathway-abundances-not-sum-to-the-community-wide-abundance-when-the---per_sequence_contrib-option-is-set)

* [What is pathway coverage?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#what-is-pathway-coverage)

* [Why aren't all pathways in the abundance output file in the coverage output file?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#why-arent-all-pathways-in-the-abundance-output-file-in-the-coverage-output-file)

### QIIME2
* [Is PICRUSt2 developed as part of QIIME2?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#is-picrust2-developed-as-part-of-qiime2)

* [Does the q2-picrust2 plugin have all the standalone functionalities?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#does-the-q2-picrust2-plugin-have-all-the-standalone-functionalities)

* [How do I install and run the PICRUSt2 QIIME2 plugin?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#how-do-i-install-and-run-the-picrust2-qiime2-plugin)

# Answers

## General

### How can I get a breakdown of which ASVs are contributing to specific functions?

In PICRUSt1 this was done with the ```metagenome_contributions.py``` script. In PICRUSt2 you will want to generate the stratified output to see these contributions. This will create a table with columns for both functions (e.g. KOs, ECs, pathways) and sequences (i.e. ASVs) along with the abundance within each sample. This stratified output will be produced when the ```--stratified``` option is set with ```picrust2_pipeline.py```. Note that this option can result in very high memory usage depending on the number of ASVs and samples due to the huge tables that can result.

## Errors and Warnings

### How do I troubleshoot this error: Error running this command: hsp.py -i 16S -t /tmp/placed_seqs.tre -p 1 -n -o /tmp/picrust2_out/16S_predicted -m mp

If no further error messages are provided then you can try re-running your command with 1 processor. Currently there is an issue where parallelized steps of the PICRUSt2 pipeline are not properly reporting clear error messages. Running these steps with the setting "--threads 1" does enable useful error messages to be returned.


### Is this message something to worry about: PendingDeprecationWarning: the matrix subclass is not the recommended way to represent matrices or deal with linear algebra

This is a numpy warning and is nothing to worry about. This will be resolved in a future release that uses updated versions of numpy and scipy. The current versions used that produce this warning and being used to be compatible with qiime2-2019.01.

The full warning looks like this:
```
$HOME/local/prg/anaconda2/envs/q2_picrust2_test/lib/python3.6/site-packages/numpy/matrixlib/defmatrix.py:68: PendingDeprecationWarning: the matrix subclass is not the recommended way to represent matrices or deal with linear algebra (see https://docs.scipy.org/doc/numpy/user/numpy-for-matlab-users.html). Please adjust your code to use regular ndarray.
    return matrix(data, dtype=dtype, copy=False)
```

### Why am I getting a "Permission denied" error when trying to clone the GitHub repository?

This is the example error output referred to:
```
Warning: Permanently added the RSA host key for IP address 'XXX.XXX.XXX.XXX' to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.
```

This error is likely due to issues with your ssh configuration. Fortunately GitHub repos can also be cloned with HTTPS. So instead of this command:
```
git clone git@github.com:picrust/picrust2.git
```

Try this:
```
git clone https://github.com/picrust/picrust2.git
```
## Pathway-level inference

### How can I determine KEGG pathway abundances from the predicted KO abundances?

KEGG is a closed source database of gene families and pathways, which means that accessing the latest mappings of gene families to pathways is not possible for many users. The Integrated Microbial Genomes database has distributed KEGG ortholog information for genomes in their database, but not mappings from gene families to pathways. Since researchers are not consistently using the most recent mappings of gene families to pathways this can cause a lot of confusion, which is why the focus of pathway-level predictions has shifted to MetaCyc pathways in PICRUSt2

Nonetheless, you can infer KEGG pathways levels by using the last publicly available mapping of KEGG orthologs to pathways (which is from around 2011) with this command:

```
pathway_pipeline.py -i KO_metagenome_out/pred_metagenome_strat.tsv -o KEGG_pathways_out --no_regroup --map picrust2/picrust2/default_files/pathway_mapfiles/KEGG_pathways_to_KO.tsv
```

This command determines the presence and abundance of pathways using the same procedure as for the default MetaCyc pathways (except that the mapping of gene families to pathways in unstructured in contrast to the structured mapping of MetaCyc RXNs to pathways). Note that the ```--no_regroup``` option is necessary, because by default gene families are regrouped to the features specified in the regroup mapfile (which regroups EC numbers to MetaCyc RXNs by default).

### How can I run categorize_by_function.py like in PICRUSt1?
The ```categorize_by_function.py``` script collapsed all gene families to **any** pathways that they could potentially be involved in. In other words, all pathways with at least one required gene family present were assumed to be present and gene families contributed equally to all pathways they are within. There are many ways to infer pathway levels from gene family abundances, but I personally dislike this approach since I believe it results in a large proportion of false positive pathways being reported. For this reason, a more stringent pathway prediction pipeline has been implemented in PICRUSt2 (identical to the approach used in HUMAnN2). In addition, ```categorize_by_function.py``` script will not work with PICRUSt2 outputs directly. See [How can I determine KEGG pathway abundances from the predicted KO abundances?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#how-can-i-determine-kegg-pathway-abundances-from-the-predicted-ko-abundances) for a different method for inferring KEGG pathways in PICRUSt2.

However, if you are determined to get this output and are comfortable working in R you can get the identical output to what ```categorize_by_function.py``` would output by using an R function shared below. **Please note that this code is not part of the official PICRUSt2 project and is simply shared here in the hopes that it will be helpful.** You can download the R code here: https://www.dropbox.com/s/x3b4996hnxz1dpc/picrust1_categorize_by_func.R?dl=1 and the legacy table of mappings from KOs to BRITE hierarchy here (which is a required input file): https://www.dropbox.com/s/1qei0k5z0lpy73m/picrust1_KO_BRITE_map.tsv?dl=1.

Note that if you use this function you could run a sanity check with a file you run through PICRUSt1 to make sure you are getting the expected output (an example of how to do this is at the bottom of the Rscript).

### Why do the stratified pathway abundances not sum to the community-wide abundance when the --per_sequence_contrib option is set?

When the "--per_sequence_contrib" option is used that means that pathway abundances and coverages are calculated for each predicted genome individually. If this option is not set then the contribution of each predicted genome to the community-wide pathway abundances is reported.

It is a little confusing to distinguish these two abundances, so here is an example.
 
Let’s say pathway X is made up of 3 reactions (A, B, and C). 

If genome 1 has 40 copies of reaction A, but no copies of B and C then the pathway won't be called as present within that particular genome. However, if genome 2 has 30 copies of B and C each then pathway X might be called as present in that genome and at an abundance of 30.

To calculate the “community-wide” pathway abundances the individual genomes aren’t considered, only the total gene family abundances overall. If there are only genomes 1 and 2 in the community then the abundances would be 40, 30, and 30 for reactions A, B, and C respectively. The harmonic mean of these 3 values is higher than 30, which is what you would get by summing the pathway abundances within each genome alone. This simple example demonstrates how the community-wide and summed per-genome pathway abundance can differ.

### What is pathway coverage?

Pathway coverage is an alternative approach to assess how likely a pathway is present (ranging from 0 to 1). It is included in the output to be consistent with how HUMAnN2 outputs pathway abundances and coverages. However, this metric is not commonly used and will typically only be used by advanced users. The coverage is based on the harmonic mean of confidence scores for each reaction in a pathway. The scores will differ depending on what the median reaction abundance is for the group being assessed (i.e. different reaction scores will be inferred if the reaction is within one predicted genome compared to across an entire sample). Since the median reaction abundance will be higher across an entire sample it’s harder to be confident in rare reactions within a sample based on this approach.

### Why aren't all pathways in the abundance output file in the coverage output file?

Not all pathways identified as present based on abundance will have coverage > 0. This is due to the different approaches used to calculate these two measures. Please see the [What is pathway coverage?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#3-what-is-pathway-coverage) question.

## QIIME2

### Is PICRUSt2 developed as part of QIIME2?

[QIIME2](https://qiime2.org/) is a framework for running many different bioinformatics tools. PICRUSt2 is an independent tool that is not developed by the QIIME2 developers. However, independent developers can create "plugins" so that their tools can be used in the QIIME2 framework. A plugin for PICRUSt2 is [available](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial) if you would like to work within the QIIME2 framework.

### Does the q2-picrust2 plugin have all the standalone functionalities?

Not all functionality is present in the PICRUSt2 plugin for QIIME2. Currently the standalone version needs to be run for more advanced analyses such as custom input tables and stratified output.

### How do I install and run the PICRUSt2 QIIME2 plugin?

Follow the instructions [here](https://library.qiime2.org/plugins/q2-picrust2) to install q2-picrust2.
A tutorial on this QIIME2 plugin can be found [here](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial).
