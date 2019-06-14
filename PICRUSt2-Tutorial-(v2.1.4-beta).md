* [Background](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#background)
  * [How to interpret PICRUSt2 output](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#how-to-interpret-picrust2-output)
  * [How to cite PICRUSt2](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#how-to-cite-picrust2)
* [Installation](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#installation)
  * [Minimum requirements to run full tutorial](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#minimum-requirements-to-run-full-tutorial)
  * [Install with bioconda](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#install-with-bioconda)
* [Tutorial dataset](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#tutorial-dataset)
  * [Download data](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#download-data)
  * [Data pre-processing](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#data-pre-processing)
* [PICRUSt2 pipeline](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#picrust2-pipeline)
  * [Place reads into reference tree](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#place-reads-into-reference-tree)
  * [Hidden-state prediction of gene families](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#hidden-state-prediction-of-gene-families)
  * [Generate metagenome predictions](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#generate-metagenome-predictions)
  * [Pathway-level inference](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#pathway-level-inference)
  * [Add functional descriptions](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#add-functional-descriptions)
* [Optionally visualize the PICRUSt2 output in STAMP](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.4-beta)#optionally-visualize-the-picrust2-output-in-stamp
)

All past and present official PICRUSt2 tutorials are listed [here](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorials). Make sure you are looking at the correct version of the tutorial.

## Background
PICRUSt2 (**P**hylogenetic **I**nvestigation of **C**ommunities by **R**econstruction of **U**nobserved **St**ates) is a software for predicting functional abundances based only on marker gene sequences.

"Function" usually refers to gene families such as KEGG orthologs and Enzyme
Classification numbers, but predictions can be made for any arbitrary trait.
Similarly, predictions are typically based on 16S rRNA gene sequencing data,
but other marker genes can also be used.

The key steps of the PICRUSt2 pipeline are indicated in the below flowchart.

[[images/PICRUSt2_flowchart.png]]

In this tutorial example 16S rRNA gene sequencing data will be used to generate
predictions for EC numbers and MetaCyc pathways.

### How to interpret PICRUSt2 output

The most important thing to keep in mind when running PICRUSt2 is that **predictions** of functional potential are output. This data can be useful for generating hypotheses, but should always be interpreted cautiously especially when focused on a single function or predictions for a single ASV (or OTU).

The final output tables produced by PICRUSt2 are essentially the read depth per ASV multiplied by the predicted function abundances per ASV. The output is calculated slightly differently depending on the file as described below, but that is the basic idea. Accordingly, the final tables are not output in terms of relative abundance and the abundances per sample will sum to a different number. 

There are many possible ways to analyze the output of PICRUSt2, such as rounding the data and using the [ALDEx2 R package](https://bioconductor.org/packages/release/bioc/html/ALDEx2.html). However, no matter what approach you use it is important to keep in mind that the data is compositional. This means that it would be inappropriate to run a Wilcoxon test (for example) on the output table without first transforming the data somehow (e.g. to relative abundance, centred-log ratio transformation, etc.).

### How to cite PICRUSt2

For now you can cite the [original PICRUSt paper](https://www.nature.com/articles/nbt.2676):

Langille MGI\*, Zaneveld J\*, Caporaso JG, McDonald D, Knights D, Reyes JA,
Clemente JC, Burkepile DE, Vega Thurber RL, Knight R, Beiko RG,
Huttenhower C. 2013. **Predictive functional profiling of microbial communities
using 16S rRNA marker gene sequences**. *Nature Biotechnology* 31:814-821 (*Joint first authors).

In addition, PICRUSt2 wraps a number of tools to generate functional predictions from amplicon sequences. **If you use PICRUSt2 you also need to cite the below tools**.

#### For phylogenetic placement of reads:
* **HMMER** ([website](http://hmmer.org/))
* **EPA-NG** ([paper](https://academic.oup.com/sysbio/advance-article/doi/10.1093/sysbio/syy054/5079844), [website](https://github.com/Pbdas/epa-ng))
* **gappa** ([paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0217050), [website](https://github.com/lczech/gappa)).

#### For hidden state prediction:
* **castor** ([paper](https://academic.oup.com/bioinformatics/article/34/6/1053/4582279), [website](https://cran.r-project.org/package=castor))

#### For pathway inference:
 * **MinPath** ([paper](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1000465), [website](http://omics.informatics.indiana.edu/MinPath/))

## Installation

### Minimum requirements to run full tutorial

PICRUSt2 is only available for Mac OS X and Linux systems (not for Windows unless you are running a Linux emulator). Before running the installation commands below you will need to [install Miniconda](https://docs.conda.io/en/latest/miniconda.html).

To run this tutorial you will need at least 16 GB of RAM, however you can still run through most of this tutorial with less RAM. The key memory-intensive step is the read placement, which you can avoid by simply downloading the expected output file and proceeding with the tutorial. When running your data you can run the [QIIME2 plugin of PICRUSt2](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial) and [use SEPP for read placement](https://github.com/picrust/picrust2/wiki/Swapping-in-SEPP-for-read-placement-with-q2-picrust2). Using this approach is much less memory intensive, but currently there are fewer options available for the QIIME2 plugin.

### Install with bioconda
The easiest way to install PICRUSt2 is with bioconda, which will install a new environment which contains all the software needed to run PICRUSt2.
```
conda create -n picrust2 -c bioconda -c conda-forge picrust2=2.1.4_b
```

When using ```conda``` you need to specifically activate environments to use them:
```
conda activate picrust2
```

## Tutorial dataset
For this tutorial we will be looking at a dataset that was originally used in a
project to determine whether knocking out
the protein [chemerin](https://en.wikipedia.org/wiki/Chemerin) affects gut
microbial composition. In this mapping file described below the genotypes of
interest can be seen: wildtype (WT) and knockout (KO). Also of importance are
the two source facilities: "PaloAlto" and "Dalhousie".

**Note that this dataset has been greatly simplified for this demonstration.**
For more details on this dataset check out the [publication in
PeerJ](https://peerj.com/articles/5494/).

### Download data

First, download, unzip, and enter the folder of tutorial files:
```
wget http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S.zip
unzip chemerin_16S.zip
cd chemerin_16S
```

You should see the three files below when you type ```ls -1```:
```
metadata.tsv
seqs.fna
table.biom
```

These files are processed datafiles rather than raw reads. We can take a look at the input FASTA file with `less` (note that with `less` you can go back to the terminal by typing `q`).
```
less seqs.fna
```

You should see:
```
>86681c8e9c64b6683071cf185f9e3419
CGGGCTCAAACGGGGAGTGACTCAGGCAGAGACGCCTGTTTCCCACGGGACACTCCCCGAGGTGCTGCATGGTTGTCGTC
AGCTCGTGCCGTGAGGTGTCGGCTTAAGTGCCATAACGAGCGCAACCCCCGCGTGCAGTTGCTAACAGATAACGCTGAGG
ACTCTGCACGGACTGCCGGCGCAAGCCGCGAGGAAGGCGGGGATGACGTCAAATCAGCACGGCCCTTACGTCCGGGGCGA
CACACGTGTTACAATGGGTGGTACAGCGGGAAGCCAGGCGGCGACGCCGAGCGGAACCCGAAATCCACTCTCAGTTCGGA
TCGGAGTCTGCAACCCGACTCCGTGAAGCTGGATTCGCTAGTAATCGCGCATCAGCCATGGCGCGGTGAATACGTTCCCG
>b7b02ffee9c9862f822c7fa87f055090
AGGTCTTGACATCCAGTGCAAACCTAAGAGATTAGGTGTTCCCTTCGGGGACGCTGAGACAGGTGGTGCATGGCTGTCGT
CAGCTCGTGTCGTGAGATGTTGGGTTAAGTCCCGCAACGAGCGCAACCCTTGTCATTAGTTGCCATCATTAAGTTGGGCA
CTCTAATGAGACTGCCGGTGACAAACCGGAGGAAGGTGGGGATGACGTCAAGTCATCATGCCCCTTATGACCTGGGCTAC
ACACGTGCTACAATGGACGGTACAACGAGAAGCGAACCTGCGAAGGCAAGCGGATCTCTTAAAGCCGTTCTCAGTTCGGA
CTGTAGGCTGCAACTCGCCTACACGAAGCTGGAATCGCTAGTAATCGCGGATCAGCACGCCGCGGTGAATACGTTCCCGG
...
```

This file contains the Amplicon Sequence Variants (ASVs) of 16S rRNA gene
sequences found across the mouse stool samples. The id of each ASV is written
on the lines starting with ">", so the id of the first sequence is
"86681c8e9c64b6683071cf185f9e3419".

These are the ids produced by the deblur
denoising pipeline so the ids of your dataset may look very different depending
on what pipeline you ran. For instance, this file could alternatively contain
Operational Taxonomic Unit (OTU) sequences; PICRUSt2 is agnostic to which
processing pipeline is used for 16S rRNA gene data. However, this file
**should not contain raw (i.e. non-denoised/unclustered) read sequences**.
In addition, the header-line for each sequence (lines starting with ">") should
only contain the sequence id. If your file has additional information on each
header-line following the sequence id [see here](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#how-can-i-restrict-a-fasta-file-to-be-the-first-field-per-line).

The next file is a bit tricky to view since it is a BIOM file which is binary
encoded (not easily viewed with a plain-text viewer). We can get a sense of
what the first few columns and rows look like by using the following command:
```
biom head -i table.biom
```

You should see:
```
# Constructed from biom file
#OTU ID	100CHE6KO	101CHE6WT	102CHE6WT	103CHE6KO	104CHE6KO
86681c8e9c64b6683071cf185f9e3419	716.0	699.0	408.0	580.0	958.0
b7b02ffee9c9862f822c7fa87f055090	51.0	98.0	96.0	91.0	223.0
663baa27cddeac43b08f428e96650bf5	112.0	29.0	45.0	35.0	75.0
abd40160e03332710641ee74b1b42816	0.0	0.0	0.0	0.0	0.0
bac85f511e578b92b4a16264719bdb2d	56.0	4.0	63.0	131.0	90.0
```

Notice, that the first column ("#OTU ID") contains the ASV ids in the FASTA file above.
**The first column of this table needs to match the ids in the FASTA file.**
The additional columns represent different samples with the counts representing
the number of reads within each of those samples. **Importantly, the input
table should contain read counts rather than relative abundance.** You can
input a rarefied table, but that is not required.

We can get more information about the rest of the table by using this command:
```
biom summarize-table -i table.biom
```

### Data pre-processing

The input tutorial datafiles have already been pre-processed, but there are a
few things you should keep in mind for your own data:

* Depending on the pipeline you used to process your raw 16S data there may be many extremely rare ASVs found across your samples. Such rare ASVs typically only add noise to analyses (especially singletons - ASVs found only by 1 read in 1 sample) and should be removed. **Reducing the number of input ASVs will also make PICRUSt2 faster and less memory intensive.**

* Similarly, it is important to check for any low-depth samples that should be removed. These can be identified based on the output of ```biom summarize-table``` above.

* The best minimum cut-offs for excluding ASVs and samples varies by dataset since these cut-offs will differ depending on the overall read depth of your dataset.

* There are many ways to filter a BIOM table, but one easy approach is [described in a QIIME2 tutorial](https://docs.qiime2.org/2019.4/tutorials/filtering/#filtering-feature-tables).

## PICRUSt2 pipeline
Now that we have and understand the data we can run PICRUSt2!

The easiest way to run PICRUSt2 is with the ```picrust2_pipeline.py``` script,
which you can see [here](https://github.com/picrust/picrust2/wiki/Full-pipeline-script).
This script automatically will run all of the steps that are described below.
However, for the purposes of the tutorial we will run each step individually so
that it is easier to follow.

First make and enter a new folder for writing the PICRUSt2 output files.
```
mkdir picrust2_out_pipeline
cd picrust2_out_pipeline
```

**When running the below commands you can swap in the number of available cores
for the 1 in ```-p 1```, which will allow many steps to be run in parallel and
speed up the pipeline.**

### Place reads into reference tree

The first step of PICRUSt2 is to insert your study ASVs into a reference tree ([details](https://github.com/picrust/picrust2/wiki/Sequence-placement)). By default, this reference tree is
based on 20,000 16S sequences from genomes in the Integrated Microbial Genomes
database. The ```place_seqs.py``` script performs this step, which specifically:

* Aligns your study ASVs with a multiple-sequence alignment of reference 16S sequences with [HMMER](http://hmmer.org/).

* Find the most likely placements of your study ASVs in the reference tree with [EPA-NG](https://github.com/Pbdas/epa-ng).

* Output a treefile with the most likely placement for each ASV as the new tips with [GAPPA](https://github.com/lczech/gappa).


You can run these steps with this command (1 minute and 13.8 GB of RAM on 1 processor):
```
place_seqs.py -s ../seqs.fna -o out.tre -p 1 \
              --intermediate intermediate/place_seqs
```

The required input is the FASTA of the ASV sequences. The key output file is
```out.tre```, which is a tree in newick format of your study ASVs and
reference 16S sequences. If you do not have enough RAM to run this command locally you can simply download the expected ```out.tre``` output file [here](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/out.tre).

There are extra options (that we could have left out):
* `-p 1` indicates how many processors to use.
* `--print_cmds` indicates that it should show us the commands that it is
running in the background.
* ```--intermediate intermediate/place_seqs``` indicates where intermediate files should be saved.
Although only the most likely placement is output for each ASV the intermediate
files can also be useful for **advanced users**. You can find these
intermediate files in ```intermediate/place_seqs/```, which includes the
JPLACE file (```intermediate/place_seqs/epa_out/epa_result.jplace```) of all
potential placements per ASV in the tree.

Note that in this case the output tree should be the same every time you run the command. However, **with larger datasets you can run into situations where a single ASV places equally well at many places in the reference tree. This can result in minor variation each time read placement is run meaning it may not be exactly reproducible.** We hope to resolve this issue in a future release.

### Hidden-state prediction of gene families
There are many approaches for inferring what the _likely_ trait values are for unknown lineages on a phylogenetic tree. PICRUSt2 uses the approaches implemented in the [castor R package](https://cran.r-project.org/package=castor). The script ```hsp.py``` runs this step in PICRUSt2 (see [details](https://github.com/picrust/picrust2/wiki/Hidden-state-prediction)), which by default will run maximum parsimony. This script predicts the missing genome for each ASV, i.e. it predicts the copy number of gene families for each ASV. Predictions for several gene family databases are possible, but we will restrict predictions to the EC number database to save time. **Note that most users will likely also want to predict KEGG orthologs as well.** We will also predict the copy number of 16S rRNA gene sequences per ASV for reasons that will become clear at the next step!

The script ```hsp.py``` can also output the nearest-sequenced taxon index (NSTI) values for each ASV (specified by the ```-n``` option), which correspond to the branch length in the tree from the placed ASV to the nearest reference 16S sequence. This metric is a rough guide for how similar an ASV is to an existing reference sequence. Predictions are more accurate for ASVs that have well-characterized close relatives.

Run ```hsp.py```, which will take 4 min and 1 GB of RAM on 1 processor with this dataset.
```
hsp.py -i 16S -t out.tre -o marker_predicted_and_nsti.tsv.gz -p 1 -n

hsp.py -i EC -t out.tre -o EC_predicted.tsv.gz -p 1
```

The output files of these commands are ```marker_predicted_and_nsti.tsv.gz``` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/marker_predicted_and_nsti.tsv.gz)) and ```EC_predicted.tsv.gz``` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_predicted.tsv.gz)). **Note that these files are gzip compressed to save space.** We can take a look at them using `zless -S` (`zless` is like `less`, but for gzipped files and the `-S` option turns off line wrapping so it is easier to see):

```
zless -S marker_predicted_and_nsti.tsv.gz
```

You should see this:
```
sequence        16S_rRNA_Count  metadata_NSTI
20e568023c10eaac834f1c110aacea18        1       0.008994
23fe12a325dfefcdb23447f43b6b896e        1       0.047617
288c8176059111c4c7fdfb0cd5afce64        4       0.44977799999999996
2a45f0b7f68a35504402988bcb8eb7fe        1       0.000101
343635a5abc8d3b1dbd2b305eb0efe32        4       0.5681
...
```

The first column is the name of ASV, followed by the predicted number of 16S copies per ASVs, followed finally by the NSTI value per ASV. When testing several datasets we found that ASVs with a NSTI score above 2 are usually noise. It can be useful to take a look at the distribution of NSTI values for your ASVs to determine how well-characterized your community is overall and whether there are any outliers.

If you take a look at ```EC_predicted.tsv.gz``` you will see a similar table:
```
sequence        EC:1.1.1.1      EC:1.1.1.10     EC:1.1.1.100    ...
20e568023c10eaac834f1c110aacea18        2       0       3    ...
23fe12a325dfefcdb23447f43b6b896e        0       0       1    ...
288c8176059111c4c7fdfb0cd5afce64        1       0       1    ...
...
```

In this table the predicted copy number of all Enzyme Classification (EC) numbers is shown for each ASV. The NSTI values per ASV are not in this table since we did not specify the ```-n``` option. EC numbers are a type of gene family defined based on the chemical reactions they catalyze. For instance, EC:1.1.1.1 corresponds to [alcohol dehydrogenase](https://enzyme.expasy.org/EC/1.1.1.1). In this tutorial we are focusing on EC numbers since they can be used to infer MetaCyc pathway levels (see below).

### Generate metagenome predictions
In the last step we predicted the copy numbers of gene families for each ASV. This output alone can be useful; however, often users are more interested in the predicted gene families weighted by the relative abundance of ASVs in their community. In other words, they are interested in inferring the **metagenomes** of the communities. This output can be produced by plugging in the BIOM table of ASV abundances per samples that we downloaded at the beginning. There are two steps performed at this stage:

* The read depth per ASV is divided by the predicted 16S copy numbers. This is performed to help control for variation in 16S copy numbers across organisms, which can result in interpretation issues. For instance, imagine an organism with 5 identical copies of the 16S gene that is at the same absolute abundance as an organism with 1 16S gene. The ASV corresponding to the first organism would erroneously be inferred to be at higher relative abundance simply because this organism had more copies of the 16S gene.

* The ASV read depths per sample (after normalizing by 16S copy number) are multiplied by the predicted gene family copy numbers per ASV. 

The `metagenome_pipeline.py` script will run these steps ([details](https://github.com/picrust/picrust2/wiki/Metagenome-prediction)), which should run in ~5 seconds:

```
metagenome_pipeline.py -i ../table.biom -m marker_predicted_and_nsti.tsv.gz -f EC_predicted.tsv.gz \
                       -o EC_metagenome_out --strat_out --metagenome_contrib
```

In the above command `--metagenome_contrib` indicates that the long-form table of how each ASV is contributing EC numbers in each sample is output. The `--strat_out` option indicates that the stratified output file, which is a wide table with many 0s indicating how ASVs contribute ECs, will also be output. These tables are two different ways of seeing the breakdown of how ASVs contribute gene families. The full stratified output table can use a lot of memory and disk space as the number of ASVs and samples increases so for most purposes you will likely just want to specify `--metagenome_contrib`. There are several output files created within the `EC_metagenome_out` directory:
* `EC_metagenome_out/pred_metagenome_unstrat.tsv.gz` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/pred_metagenome_unstrat.tsv.gz)) - overall EC number abundances per sample.
* `EC_metagenome_out/pred_metagenome_strat.tsv.gz` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/pred_metagenome_strat.tsv.gz)) - EC number abundances per sample stratified by the contributing ASVs.
* `EC_metagenome_out/metagenome_contrib.tsv.gz` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/metagenome_contrib.tsv.gz)) - A table breaking down how the ASVs contribute to gene family abundances in each sample. Note that this table is a more memory efficient and is an alternative format to the stratified table above.
* `EC_metagenome_out/seqtab_norm.tsv.gz` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/seqtab_norm.tsv.gz)) - the ASV abundance table normalized by predicted 16S copy number.
* `EC_metagenome_out/weighted_nsti.tsv.gz` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/weighted_nsti.tsv.gz)) - the mean NSTI value per sample (when taking into account the relative abundance of the ASVs). This file can be useful for identifying outlier samples in your dataset. In PICRUSt1 weighted NSTI values 
< 0.06 and > 0.15 were suggested as good and high, respectively. The cut-offs can be useful for getting a ball-park of how your samples compare to other datasets, but a weighted NSTI score > 0.15 does not necessarily mean that the predictions are meaningless.


Take a look at the EC prediction tables with `less` as before.

```
zless -S EC_metagenome_out/pred_metagenome_unstrat.tsv.gz
```

You should see a table like this:

```
function        100CHE6KO       101CHE6WT       102CHE6WT       ...
EC:1.1.1.1      1432.0  1967.5  1408.5  ...
EC:1.1.1.100    2034.0  2748.16 2443.5  ...
EC:1.1.1.103    0.0     0.0     0.0     ...
```

This table is similar to the ASV abundance table except that the rows are gene families rather than ASVs. **It is important to note that this output is not in relative abundance and even if you input a rarified BIOM table the columns of this table will not sum to the same number!**

Now look at the stratified output:

```
function        sequence        100CHE6KO       101CHE6WT       ...
EC:1.1.1.1      20e568023c10eaac834f1c110aacea18        52.0    1034.0  ...
EC:1.1.1.1      288c8176059111c4c7fdfb0cd5afce64        25.5    22.5       ...
EC:1.1.1.1      2a45f0b7f68a35504402988bcb8eb7fe        0.0     0.0       ...
...
```

Notice the additional second column in this table that indicates which ASVs contributes to each EC. This output can be useful if you are interested in identifying which ASVs are the top contributors to a given function.

Lastly an alternative way of looking at the stratified gene families was specified by the `--metagenome_contrib` option, which writes the contributions of each ASV to the file `EC_metagenome_out/metagenome_contrib.tsv.gz`. Take a look at this file and you should see:

```
Sample  Gene    OTU     OTUAbundanceInSample    GeneCountPerGenome      CountContributedByOTU
100CHE6KO       EC:1.1.1.1      20e568023c10eaac834f1c110aacea18        1.9607843137254901      2       3.9215686274509802
100CHE6KO       EC:1.1.1.1      288c8176059111c4c7fdfb0cd5afce64        1.9230769230769231      1       1.9230769230769231
100CHE6KO       EC:1.1.1.1      343635a5abc8d3b1dbd2b305eb0efe32        1.206636500754148       1       1.206636500754148
...
```

This filetype was recently added to PICRUSt2 and can be used to several programs like [BURRITO](http://borenstein-lab.github.io/burrito/) and [MIMOSA](https://github.com/borenstein-lab/MIMOSA). The **relative abundance** (in terms of % after normalizing by 16S copy number) of each OTU per sample is under the `OTUAbundanceInSample` and the predicted copy number of each gene family is under `GeneCountPerGenome`. The last column, `CountContributedByOTU`, is simply the multiplication of these two columns. Note that the column names refer to "OTUs" simply for backwards compatibility - the labels under the `OTU` column in this case are actually ASVs. This "long-form" table is much more memory efficient to work with than the stratified table above. One thing to watch out for is that if you want to input this table of ASV contributions to another tool you should not use the `--min_reads` and `--min_samples` option to collapse rare ASVs to the  `RARE` category since treating rare taxa as a single taxon would likely be inappropriate (this will not happen by default).

### Pathway-level inference

The last major step of the PICRUSt2 pipeline is to infer pathway-level abundances with `pathway_pipeline.py` ([details](https://github.com/picrust/picrust2/wiki/Infer-pathway-abundances)).

By default this script infers MetaCyc pathway abundances based on EC number abundances, although different gene families and pathways can also be optionally specified. This script performs a number of steps *by default*, which are based on the approach implemented in [HUMAnN2](https://bitbucket.org/biobakery/humann2/wiki/Home):
* Regroups EC numbers to MetaCyc reactions.
* Infers which MetaCyc pathways are present based on these reactions with [MinPath](http://omics.informatics.indiana.edu/MinPath/).
* Calculates and returns the abundance of pathways identified as present.

You can run these steps with this command, which should take < 2 min and very little RAM with this dataset:
```
pathway_pipeline.py -i EC_metagenome_out/pred_metagenome_strat.tsv.gz \
                    -o pathways_out -p 1
```

The output of this script are in the ```pathways_out``` folder. These include both unstratified ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/pathways_out/path_abun_unstrat.tsv.gz)) and stratified ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/pathways_out/path_abun_strat.tsv.gz)) MetaCyc pathway abundances, similar to the EC number tables above. **Note that this stratified output was output since a stratified gene family table was input**. This default stratified pathway abundance table represents how much each ASV is contributing to the _community-wide_ pathway abundance and not what the pathway abundance is predicted to be within the predicted genome of that ASV alone. For that output you would need to use the ```--per_sequence_contrib``` option, which is more computationally intensive to run since pathways need to be inferred for each individual ASV. A further discussion of the difference between these stratified pathway outputs is found [here](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions#why-do-the-stratified-pathway-abundances-not-sum-to-the-community-wide-abundance-when-the---per_sequence_contrib-option-is-set).

### Add functional descriptions
Finally, it can be useful to have a description of each functional id in the output abundance tables. The below commands will add these descriptions as new column in gene family and pathway abundance tables ([details](https://github.com/picrust/picrust2/wiki/Add-descriptions)):

```
add_descriptions.py -i EC_metagenome_out/pred_metagenome_unstrat.tsv.gz -m EC \
                    -o EC_metagenome_out/pred_metagenome_unstrat_descrip.tsv.gz

add_descriptions.py -i pathways_out/path_abun_unstrat.tsv.gz -m METACYC \
                    -o pathways_out/path_abun_unstrat_descrip.tsv.gz
```

Note that the mapping of function ids to descriptions can also be found in the files within this folder of the PICRUSt2 repository: ```picrust2/picrust2/default_files/description_mapfiles/```.

## Optionally visualize the PICRUSt2 output in STAMP
As mentioned above, there are many possible ways to analyze the PICRUSt2 output. [STAMP](http://kiwi.cs.dal.ca/Software/STAMP) is one tool that can be used that requires no background in scripting languages. **This tool is very useful for visualizing microbiome data, but note that there are better alternatives for conducting statistical tests with compositional data** (such as the [ALDEx2 R package](https://bioconductor.org/packages/release/bioc/html/ALDEx2.html)).

1: Install STAMP (this has to be installed on a local machine, not a server since it has a graphical interface)
* Windows: [Download](https://github.com/dparks1134/STAMP/releases/download/v2.1.3/STAMP_2_1_3.exe) and install.
* Mac or Linux:

```
conda deactivate
conda install -c bioconda stamp
```

Then simply type the following to start:
```
stamp
```

2: If you ran PICRUSt2 on a remote server you will need to download and uncompress `path_abun_unstrat_descrip.tsv.gz` and `metadata.tsv` to your own computer. You can use WinSCP (for Windows) or CyberDuck (for Mac).

3: Start up STAMP and load in the `path_abun_unstrat_descrip.tsv` as the **Profile File**, and the `metadata.tsv` file as the **Group metadata file**. You can now explore the data overall with heatmaps and ordination tools like PCA or alternatively compare boxplots of the relative abundance of individual predicted pathways.
