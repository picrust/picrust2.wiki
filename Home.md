## Getting help with PICRUSt2

If you are trying to run PICRUSt2 and need help, you can post questions on the [PICRUSt-users Google Group](https://groups.google.com/g/picrust-users). Before doing so, please read through the [Frequently Asked Questions page](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions) (including the information on troubleshooting and the information on what to post in an error/issue report) as well as the other information on this Wiki (including the [information on how PICRUSt2 works and what it does](https://github.com/picrust/picrust2/wiki/How-does-PICRUSt2-work%3F-What-does-it-do%3F)) and use the search function within the Google Group as well as this Github page to check that your question hasn't been asked before. 

If you think that there is a bug in the PICRUSt2 code, you can post about this on the Issues page. 


## PICRUSt2 

PICRUSt2 (**P**hylogenetic **I**nvestigation of **C**ommunities by **R**econstruction of **U**nobserved **St**ates) is a software for predicting functional abundances based only on marker gene sequences. Check out the paper [here](https://www.nature.com/articles/s41587-020-0548-6).

"Function" usually refers to gene families such as KEGG orthologs and Enzyme Classification numbers, but predictions can be made for any arbitrary trait. Similarly, predictions are typically based on 16S rRNA gene sequencing data, but other marker genes can also be used. 

On this wiki you will find descriptions of the scripts, installation instructions, and workflows. See the right side-bar for details.

PICRUSt2 includes these and other improvements over the original version:
* Allow users to predict functions for any 16S sequences. Representative sequences from OTUs or amplicon sequence variants (e.g. DADA2 and deblur output) can be used as input by taking a sequence placement approach
* Database of reference genomes used for prediction has been expanded by >10X.
* Addition of hidden-state prediction algorithms from the ```castor``` R package.
* Allows output of MetaCyc ontology predictions that will be comparable with common shotgun metagenomics outputs.
* Inference of pathway abundances now relies on MinPath, which makes these predictions more stringent.

## PICRUSt2 Flowchart
[[images/PICRUSt2_flowchart.png]]

## PICRUSt2 database

We have recently updated the default database used by PICRUSt2 to the PICRUSt2-SC. Please see the full details [here](https://github.com/picrust/picrust2/wiki/PICRUSt2%E2%80%90SC-database) and our paper [here](https://academic.oup.com/bioinformatics/article/41/5/btaf269/8121151).

## Citations
PICRUSt2 wraps a number of tools to generate functional predictions from amplicon sequences. **The PICRUSt2 paper can be found [here](https://www.nature.com/articles/s41587-020-0548-6) and the Application Note describing the PICRUSt2-SC database can be found [here](https://academic.oup.com/bioinformatics/article/41/5/btaf269/8121151). However, if you use PICRUSt2 you also need to cite the below tools**.

### For phylogenetic placement of reads:
* **EPA-NG** ([paper](https://academic.oup.com/sysbio/advance-article/doi/10.1093/sysbio/syy054/5079844), [website](https://github.com/Pbdas/epa-ng)) - Default placement option.
* **gappa** ([paper](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btaa070/5722201), [website](https://github.com/lczech/gappa))
* **SEPP** ([paper](https://www.worldscientific.com/doi/abs/10.1142/9789814366496_0024), [website](https://github.com/smirarab/sepp)) - If alternative placement option used.

### For hidden state prediction:
* **castor** ([paper](https://academic.oup.com/bioinformatics/article/34/6/1053/4582279), [website](https://cran.r-project.org/package=castor))

### For pathway inference:
 * **MinPath** ([paper](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000465), [website](http://omics.informatics.indiana.edu/MinPath/)) - A modified version of this tool from the HMP project is packaged with PICRUSt2. This tool was released under the GNU General Public License.

