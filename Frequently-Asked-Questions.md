# Questions

1. [Why am I getting a "Permission denied" error when trying to clone the GitHub repository?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#1-why-am-i-getting-a-permission-denied-error-when-trying-to-clone-the-github-repository)

2. [Why do the stratified pathway abundances not sum to the community-wide abundance when the --per_sequence_contrib option is set?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#2-why-do-the-stratified-pathway-abundances-not-sum-to-the-community-wide-abundance-when-the---per_sequence_contrib-option-is-set)

3. [What is pathway coverage?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#3-what-is-pathway-coverage)

4. [Why aren't all pathways in the abundance output file in the coverage output file?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#4-why-arent-all-pathways-in-the-abundance-output-file-in-the-coverage-output-file)

5. [Is PICRUSt2 developed as part of QIIME2?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#5-is-picrust2-developed-as-part-of-qiime2)

6. [Does the q2-picrust2 plugin have all the standalone functionalities?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#6-does-the-q2-picrust2-plugin-have-all-the-standalone-functionalities)

7. [How do I install and run the PICRUSt2 QIIME2 plugin?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#7-how-do-i-install-and-run-the-picrust2-qiime2-plugin)

# Answers

### 1. Why am I getting a "Permission denied" error when trying to clone the GitHub repository?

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

### 2. Why do the stratified pathway abundances not sum to the community-wide abundance when the --per_sequence_contrib option is set?

When the "--per_sequence_contrib" option is used that means that pathway abundances and coverages are calculated for each predicted genome individually. If this option is not set then the contribution of each predicted genome to the community-wide pathway abundances is reported.

It is a little confusing to distinguish these two abundances, so here is an example.
 
Let’s say pathway X is made up of 3 reactions (A, B, and C). 

If genome 1 has 40 copies of reaction A, but no copies of B and C then the pathway won't be called as present within that particular genome. However, if genome 2 has 30 copies of B and C each then pathway X might be called as present in that genome and at an abundance of 30.

To calculate the “community-wide” pathway abundances the individual genomes aren’t considered, only the total gene family abundances overall. If there are only genomes 1 and 2 in the community then the abundances would be 40, 30, and 30 for reactions A, B, and C respectively. The harmonic mean of these 3 values is higher than 30, which is what you would get by summing the pathway abundances within each genome alone. This simple example demonstrates how the community-wide and summed per-genome pathway abundance can differ.

### 3. What is pathway coverage?

Pathway coverage is an alternative approach to assess how likely a pathway is present (ranging from 0 to 1). It is included in the output to be consistent with how HUMAnN2 outputs pathway abundances and coverages. However, this metric is not commonly used and will typically only be used by advanced users. The coverage is based on the harmonic mean of confidence scores for each reaction in a pathway. The scores will differ depending on what the median reaction abundance is for the group being assessed (i.e. different reaction scores will be inferred if the reaction is within one predicted genome compared to across an entire sample). Since the median reaction abundance will be higher across an entire sample it’s harder to be confident in rare reactions within a sample based on this approach.

### 4. Why aren't all pathways in the abundance output file in the coverage output file?

Not all pathways identified as present based on abundance will have coverage > 0. This is due to the different approaches used to calculate these two measures. Please see the [What is pathway coverage?](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#3-what-is-pathway-coverage) question.

### 5. Is PICRUSt2 developed as part of QIIME2?

[QIIME2](https://qiime2.org/) is a framework for running many different bioinformatics tools. PICRUSt2 is an independent tool that is not developed by the QIIME2 developers. However, independent developers can create "plugins" so that their tools can be used in the QIIME2 framework. A plugin for PICRUSt2 is [available](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial) if you would like to work within the QIIME2 framework.

### 6. Does the q2-picrust2 plugin have all the standalone functionalities?

Not all functionality is present in the PICRUSt2 plugin for QIIME2. Currently the standalone version needs to be run for more advanced analyses such as custom input tables and stratified output.

### 7. How do I install and run the PICRUSt2 QIIME2 plugin?

Follow the instructions [here](https://library.qiime2.org/plugins/q2-picrust2) to install q2-picrust2.
A tutorial on this QIIME2 plugin can be found [here](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial).
