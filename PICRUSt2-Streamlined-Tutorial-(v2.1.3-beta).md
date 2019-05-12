This is the streamlined version of the PICRUSt2 tutorial, which focuses on the commands to run. You can find the full tutorial [here](https://github.com/picrust/picrust2/wiki/PICRUSt2-Tutorial-(v2.1.3-beta)). You can see descriptions of the arguments and options used by each script by typing the script name followed by `--help`.

### How to interpret PICRUSt2 output

The most important thing to keep in mind when running PICRUSt2 is that **predictions** of functional potential are output. This data can be useful for generating hypotheses, but should always be interpreted cautiously especially when focused on a single function or predictions for a single ASV (or OTU).

The final output tables produced by PICRUSt2 are essentially the read depth per ASV multiplied by the predicted function abundances per ASV. The output is calculated slightly differently depending on the file as described below, but that is the basic idea. Accordingly, the final tables are not output in terms of relative abundance and the abundances per sample will sum to a different number. 

There are many possible ways to analyze the output of PICRUSt2, such as rounding the data and using the [ALDEx2 R package](https://bioconductor.org/packages/release/bioc/html/ALDEx2.html). However, no matter what approach you use it is important to keep in mind that the data is compositional. This means that it would be inappropriate to run a Wilcoxon test (for example) on the output table without first transforming the data somehow (e.g. to relative abundance, centred-log ratio transformation, etc.).

## Installation

### Minimum requirements to run full tutorial

PICRUSt2 is only available for Mac OS X and Linux systems (not for Windows). Before running the installation commands below you will need to [install Miniconda](https://docs.conda.io/en/latest/miniconda.html).

To run this tutorial you will need at least 16 GB of RAM, however you can still run through most of this tutorial with less RAM. The key memory-intensive step is the read placement, which you can avoid by simply downloading the expected output file and proceeding with the tutorial. When running your data you can run the [QIIME2 plugin of PICRUSt2](https://github.com/picrust/picrust2/wiki/q2-picrust2-Tutorial) and [use SEPP for read placement](https://github.com/picrust/picrust2/wiki/Swapping-in-SEPP-for-read-placement-with-q2-picrust2). Using this approach is much less memory intensive, but currently there are fewer options available for the QIIME2 plugin.

### Install with bioconda
The easiest way to install PICRUSt2 is with bioconda, which will install a new environment which contains all the software needed to run PICRUSt2.
```
conda create -n picrust2 -c bioconda -c conda-forge picrust2
```

When using ```conda``` you need to specifically activate environments to use them:
```
conda activate picrust2
```

### Download tutorial dataset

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

We can get more information about the rest of the table using this command:
```
biom summarize-table -i table.biom
```

## PICRUSt2 pipeline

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

The first step of PICRUSt2 is to insert your study ASVs into a reference tree ([details](https://github.com/picrust/picrust2/wiki/Sequence-placement)).

You can run this step with this command (1 minute and 13.8 GB of RAM on 1 processor):
```
place_seqs.py -s ../seqs.fna -o out.tre -p 1 \
              --intermediate intermediate/place_seqs
```

The required input is the FASTA of the ASV sequences. The key output file is
```out.tre```, which is a tree in newick format of your study ASVs and
reference 16S sequences. If you do not have enough RAM to run this command locally you can simply download the expected ```out.tre``` output file [here](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/out.tre).

### Hidden-state prediction of gene families

Run ```hsp.py```, which will take 4 min and 1 GB of RAM on 1 processor with this dataset. **Note that if you see a "FutureWarning" you can ignore that message.**
```
hsp.py -i 16S -t out.tre -o marker_predicted_and_nsti.tsv -p 1 -n

hsp.py -i EC -t out.tre -o EC_predicted.tsv -p 1
```

The output files of these commands are ```marker_predicted_and_nsti.tsv``` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/marker_predicted_and_nsti.tsv)) and ```EC_predicted.tsv``` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_predicted.tsv)).

### Generate metagenome predictions

The `metagenome_pipeline.py` script will output tables of gene family predictions per sample ([see details](https://github.com/picrust/picrust2/wiki/Metagenome-prediction)), which should run in ~3 seconds:

```
metagenome_pipeline.py -i ../table.biom -m marker_predicted_and_nsti.tsv -f EC_predicted.tsv \
                       -o EC_metagenome_out --strat_out 
```

In the above command the `--strat_out` option indicates that we also want the stratified output file (the ASVs contributing to each function). There are several output files created within the `EC_metagenome_out` directory:
* `EC_metagenome_out/pred_metagenome_unstrat.tsv` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/pred_metagenome_unstrat.tsv)) - overall EC number abundances per sample.
* `EC_metagenome_out/pred_metagenome_strat.tsv` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/pred_metagenome_strat.tsv)) - EC number abundances per sample stratified by the contributing ASVs.
* `EC_metagenome_out/seqtab_norm.tsv` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/seqtab_norm.tsv)) - the ASV abundance table normalized by predicted 16S copy number.
* `EC_metagenome_out/weighted_nsti.tsv` ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/EC_metagenome_out/weighted_nsti.tsv)) - the mean NSTI value per sample (when taking into account the relative abundance of the ASVs). This file can be useful for identifying outlier samples in your dataset. In PICRUSt1 weighted NSTI values 
< 0.06 and > 0.15 were suggested as good and high, respectively. The cut-offs can be useful for getting a ball-park of how your samples compare to other datasets, but a weighted NSTI score > 0.15 does not necessarily mean that the predictions are meaningless.


### Pathway-level inference

The last major step of the PICRUSt2 pipeline is to infer pathway-level abundances with `pathway_pipeline.py` ([details](https://github.com/picrust/picrust2/wiki/Infer-pathway-abundances)), which you can run with this command (< 2 min):
```
pathway_pipeline.py -i EC_metagenome_out/pred_metagenome_strat.tsv \
                    -o pathways_out -p 1
```

The output of this script are in the ```pathways_out``` folder. These include both unstratified ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/pathways_out/path_abun_unstrat.tsv)) and stratified ([download](http://kronos.pharmacology.dal.ca/public_files/tutorial_datasets/picrust2_tutorial_files/chemerin_16S_output/pathways_out/path_abun_strat.tsv)) MetaCyc pathway abundances, similar to the EC number tables above. **Note that this stratified output was output since a stratified gene family table was input**.

### Add functional descriptions
Finally, it can be useful to have a description of each functional id in the output abundance tables. The below commands will add these descriptions as new column in gene family and pathway abundance tables ([details](https://github.com/picrust/picrust2/wiki/Add-descriptions)):

```
add_descriptions.py -i EC_metagenome_out/pred_metagenome_unstrat.tsv -m EC \
                    -o EC_metagenome_out/pred_metagenome_unstrat_descrip.tsv

add_descriptions.py -i pathways_out/path_abun_unstrat.tsv -m METACYC \
                    -o pathways_out/path_abun_unstrat_descrip.tsv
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

2: If you ran PICRUSt2 on a remote server you will need to download `path_abun_unstrat_descrip.tsv` and `metadata.tsv` to your own computer. You can use WinSCP (for Windows) or CyberDuck (for Mac).

3: Start up STAMP and load in the `path_abun_unstrat_descrip.tsv` as the **Profile File**, and the `metadata.tsv` file as the **Group metadata file**. You can now explore the data overall with heatmaps and ordination tools like PCA or alternatively compare boxplots of the relative abundance of individual predicted pathways.
