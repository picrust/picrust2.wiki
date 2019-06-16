PICRUSt2 (**P**hylogenetic **I**nvestigation of **C**ommunities by **R**econstruction of **U**nobserved **St**ates) is a software for predicting functional abundances based only on marker gene sequences. Check out the pre-print [here](https://www.biorxiv.org/content/10.1101/672295v1).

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

## Citations
PICRUSt2 wraps a number of tools to generate functional predictions from amplicon sequences. **The citation for PICRUSt2 is currently [this pre-print](https://www.biorxiv.org/content/10.1101/672295v1). However, if you use PICRUSt2 you also need to cite the below tools**.

### For phylogenetic placement of reads:
* **HMMER** ([website](http://hmmer.org/))
* **EPA-NG** ([paper](https://academic.oup.com/sysbio/advance-article/doi/10.1093/sysbio/syy054/5079844), [website](https://github.com/Pbdas/epa-ng))
* **gappa** ([paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0217050), [website](https://github.com/lczech/gappa)).

### For hidden state prediction:
* **castor** ([paper](https://academic.oup.com/bioinformatics/article/34/6/1053/4582279), [website](https://cran.r-project.org/package=castor))

### For pathway inference:
 * **MinPath** ([paper](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000465), [website](http://omics.informatics.indiana.edu/MinPath/)) - A modified version of this tool from the HMP project is packaged with PICRUSt2. This tool was released under the GNU General Public License.

