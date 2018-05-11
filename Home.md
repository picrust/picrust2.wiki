# PICRUSt2

**Welcome to the PICRUSt2 website! Here you will find descriptions of the scripts, installation instructions, and workflows. See the right side-bar for details.**

We are planning to publish PICRUSt2 by the end of 2018. It includes these and other improvements:
* Allow users to predict functions for _de novo_ clustered sequences (e.g. DADA2 and deblur output) by taking a sequence placement approach
* Updated pre-calculated files with additional genomes and gene families.
* Addition of hidden-state prediction algorithms from the ```castor``` R package.
* Allows output of MetaCyc ontology predictions that will be comparable with common shotgun metagenomics outputs.
* Inference of pathway abundances now relies on MinPath, which makes these predictions more stringent.

If you come across and issues or you have comments, please post to the [picrust google group](https://groups.google.com/forum/#!forum/picrust-users).

## PICRUSt2 Flowchart
[[images/PICRUSt2_flowchart.png]]

## Citations
PICRUSt2 wraps a number of tools to generate functional predictions from amplicon sequences. **If you use PICRUSt2 you also need to cite the below tools**.

### For phylogenetic placement of reads:
* [PaPaRa](https://academic.oup.com/bioinformatics/article/27/15/2068/400617)
* [EPA-NG](https://www.biorxiv.org/content/early/2018/03/29/291658)
* [gappa](https://github.com/lczech/gappa), which is based on the [genesis library](https://github.com/lczech/genesis).

### For hidden state prediction:
* [castor](https://academic.oup.com/bioinformatics/article/34/6/1053/4582279)

### For pathway inference:
 * [MinPath](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000465) - A modified version of this tool from the HMP project is also packaged with PICRUSt2. This tool was releasd under the GNU General Public License. [Source code](http://omics.informatics.indiana.edu/MinPath/).

