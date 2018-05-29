Welcome to the PICRUSt2 website! Here you will find descriptions of the scripts, installation instructions, and workflows. See the right side-bar for details.

PICRUSt2 includes these and other improvements:
* Allow users to predict functions for any 16S sequences. Representative sequences from OTUs or amplicon sequence variants (e.g. DADA2 and deblur output) can be used as input by taking a sequence placement approach
* Database of reference genomes used for prediction has been expanded by >10X.
* Addition of hidden-state prediction algorithms from the ```castor``` R package.
* Allows output of MetaCyc ontology predictions that will be comparable with common shotgun metagenomics outputs.
* Inference of pathway abundances now relies on MinPath, which makes these predictions more stringent.

## PICRUSt2 Flowchart
[[images/PICRUSt2_flowchart.png]]

## Citations
PICRUSt2 wraps a number of tools to generate functional predictions from amplicon sequences. **If you use PICRUSt2 you also need to cite the below tools**.

### For phylogenetic placement of reads:
* **PaPaRa** ([paper](https://academic.oup.com/bioinformatics/article/27/15/2068/400617), [website](https://github.com/sim82/papara_nt)) - Static binaries are [available here](http://www.exelixis-lab.org/software.html).
* **EPA-NG** ([pre-print](https://www.biorxiv.org/content/early/2018/03/29/291658), [website](https://github.com/Pbdas/epa-ng))
* **gappa** ([website](https://github.com/lczech/gappa)) - wrapper for the [genesis library](https://github.com/lczech/genesis).

### For hidden state prediction:
* **castor** ([paper](https://academic.oup.com/bioinformatics/article/34/6/1053/4582279), [website](https://cran.r-project.org/package=castor))

### For pathway inference:
 * **MinPath** ([paper](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000465), [website](http://omics.informatics.indiana.edu/MinPath/)) - A modified version of this tool from the HMP project is packaged with PICRUSt2. This tool was released under the GNU General Public License.

