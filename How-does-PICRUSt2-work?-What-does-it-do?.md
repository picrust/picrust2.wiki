PICRUSt2 aims to *predict* the functional content of microbial communities based on amplicon/marker gene sequences. Very simply, PICRUSt2 takes information about which microbes are present in a sample and predicts what these microbes might be doing. PICRUSt2 compares the marker gene sequences from a sample to known genomes from similar microbes in order to predict the genes that are likely present and what functions they might perform. The most common functions that we are trying to predict are enzymes ([**E**nzyme **C**ommission [EC] numbers](https://zymvol.com/2024/01/30/whats-an-ec-number-how-to-interpret-it/) or [KEGG orthologs](https://www.genome.jp/kegg/ko.html)). 

We also recommend having a read through of the other pages on this Wiki (see the right-hand sidebar), particularly the page on the [Key limitations of PICRUSt2](https://github.com/picrust/picrust2/wiki/Key-Limitations). 

## Input

In order to use PICRUSt2 you will need some processed amplicon sequencing data. You will need representative sequences in [fasta format](https://en.wikipedia.org/wiki/FASTA_format) and a feature table. If you have your raw sequences in [fastq format](https://en.wikipedia.org/wiki/FASTQ_format) and haven't processed them yet, you are not ready to run PICRUSt2 yet. [QIIME2](https://qiime2.org/) contains many different options for processing your data, has well-documented tutorials, and has extensive support available through their [forum](https://forum.qiime2.org/). There are also other options for processing your data, but we recommend starting there and then coming back to PICRUSt2 when you are ready and have your representative sequences and feature table. 

#### 1. Representative sequences 

Most commonly these are **A**mplicon **S**equence **V**ariants (ASVs) or **O**perational **T**axonomic **U**nits (OTUs) - in a fasta file. This should look something like this:

<img width="543" alt="Screenshot 2025-03-31 at 10 02 16 am" src="https://github.com/user-attachments/assets/05d77a5c-ecc2-4cea-9faf-df5ed5e179ab" />

All of the sequences within your study should be in a single fasta file. 

#### 2. A feature table

A table (in [tab-delimited](https://en.wikipedia.org/wiki/Tab-separated_values) or [BIOM](https://biom-format.org/) format) containing the abundance of these sequences within your samples. This should look something like this:

<img width="520" alt="Screenshot 2025-03-31 at 10 08 03 am" src="https://github.com/user-attachments/assets/84cb9919-ba88-44e6-b668-fac3bf7ebba4" />

## PICRUSt2 workflow

PICRUSt2 is carrying out several steps in order to get functional predictions for your data:
#### 1. Finding the reference genomes that best match your sequences
##### This is done by:
- Creating a multiple sequence alignment of your representative sequences against the PICRUSt2 database reference sequences.
- Inserting the representative sequences into the PICRUSt2 database reference phylogenetic trees for bacteria and archaea.
- Determining whether each representative sequence fits best in the bacterial or the archaeal phylogenetic tree. To do this, Nearest Sequenced Taxon Indices (NSTI) are calculated between your sequences and the PICRUSt2 database reference sequences. PICRUSt2 then looks at whether this value is smaller for the bacterial or the archaeal reference sequences. 

#### 2. Predict the gene family copy number for each of your sequnences (also called hidden-state prediction)
##### This will be done for each functional category that you tell PICRUSt2 to use (provided that they exist in the PICRUSt2 database). Options here are:
- [EC numbers](https://zymvol.com/2024/01/30/whats-an-ec-number-how-to-interpret-it/)
- [KEGG orthologs](https://www.genome.jp/kegg/ko.html)
- [BiGG reactions](http://bigg.ucsd.edu/)
- [**C**arbohydrate-**A**ctive En**zy**mes (CAZy)](https://www.cazy.org/)
- Gene names
- [Gene Ontology (GO) annotations](https://geneontology.org/)
- [Protein Family (Pfam)](https://pfam.xfam.org/)

##### This is done by:
- Looking at the gene content of the surrounding tree branches
- Predicting the gene content of each representative sequence based on the ancestral state
- There are several different methods for doing this, and [maximum parsimony](https://www.rdocumentation.org/packages/castor/versions/1.6.1/topics/hsp_max_parsimony) is the default

#### 3. Determine gene family abundance per sample
##### This is done by:
- Normalising the input sequence abundance table (feature table) by the marker gene copy number (e.g. for 16S sequencing data, the sequence abundance table will be normalised by the predicted 16S copy number)
- Multiply the abundances of each gene family by the abundance of the representative sequences to determine the predicted abundance per sample

#### 4. Infer pathway abundances

We are often interested in the abundance of functional pathways within our samples. These are calculated using the same approach as in [HUMAnN](http://huttenhower.sph.harvard.edu/humann2) based on the abundances of gene families (EC numbers by default) that can be linked to reactions within pathways ([MetaCyc pathways](https://metacyc.org/) by default). 

##### This is done by:
- Regrouping EC numbers to MetaCyc pathways
- Calculating the harmonic mean of key reactions within the pathway

<details>
  <summary><h5>More details:</h5></summary>

  Pathway abundances are calculated as the harmonic mean of the key reaction abundances in a sample (the distinction of "key" reactions is for structured pathways like MetaCyc, which have both optional and key reactions). There are some other subtleties as well, such as gap filling by default (setting the reaction/gene with the lowest abundance to be that of the second-lowest abundance), and including optional reactions to some degree as well. Specifically, optional reactions with abundance > harmonic mean based on key reactions alone are included in the calculation. Last, there can be nested pathways/sub-pathways in the structures, which are computed recursively (i.e., the abundance of a sub-pathway is computed and then its abundance is treated just like that of any other reaction). This overall approach was used to keep the output as similar as possible to HUMAnN2.

  The MetaCyc reaction abundances are based on the predicted EC number abundances (the mapping file ```ec_level4_to_metacyc_rxn.tsv```, which is in ```picrust2/default_files/pathway_mapfiles```, shows how they are linked). Note that mainly the EC numbers and MetaCyc reactions are 1:1 links, but not all.

  Because the MetaCyc reactions are based on regrouping the predicted EC numbers the resulting pathway predictions also partially correspond to the original read counts. To understand this, it's important understand how the EC gene family abundances are calculated per ASV: by default, the read depth per ASV is divided by the predicted number of 16S rRNA genes and then multiplied by the predicted copy number of each EC number.

  There are some further details about these options within the [FAQ](https://github.com/picrust/picrust2/wiki/Frequently-Asked-Questions).

</details>

### Running the PICRUSt2 workflow

Most users will just want to run the full PICRUSt2 workflow, which contains all of the steps described above. You can find details on running the [full pipeline here](https://github.com/picrust/picrust2/wiki/Full-pipeline-script), and for other detailed tutorials like installation and understanding the output from PICRUSt2, please see the other links in the sidebar on the right of the page.

If you want to understand more about each of these steps or run any of them separately (this can be particularly useful if you are trying to troubleshoot a step), see the details on the [Workflow page here](https://github.com/picrust/picrust2/wiki/Workflow). 

## PICRUSt2 database

The databases used for PICRUSt2 predictions will be constructed based on functional annotations obtained for reference genomes. They contain several key components:

#### 1. Tables of functional annotations for the genomes included in the database

#### 2. An aligned fasta file containing the sequences for the marker gene of interest for all genomes within the database
I.e., when we have carried out a study interested in bacteria or archaea within a microbial community, we will often have sequences the 16S rRNA gene, so this file would contain 16S rRNA gene sequences for all genomes within the database. If we are interested in fungi, this would likely be the ITS2 gene. 

#### 3. A phylogenetic tree containing all of the genomes included in the database
We will also typically need some other files containing information about how the tree was built, or how the sequences fit best in the tree

When PICRUSt2 was first introduced, the default database of genomes used for 16S rRNA gene predictions used 20,000 [IMG/JGI genomes](https://img.jgi.doe.gov/) and functional annotations provided by IMG for functional prediction. We recently updated the database to use 27,870 [GTDB genomes](https://gtdb.ecogenomic.org/) and functionally annotated these genomes using [EggNOG](http://eggnog5.embl.de/#/app/home). You can see some more information about both of these databases [here](https://github.com/picrust/picrust2/wiki/PICRUSt2%E2%80%90SC-database). We also provide 18S and ITS files for fungi, although we have not updated these since PICRUSt2 was introduced. 

For most users - particularly beginners to bioinformatics - we recommend that you use the default databases. For more advanced users, we have provided details on adding custom traits to the default database used by PICRUSt2 [here](https://github.com/picrust/picrust2/wiki/Creating-a-custom-trait-table), and if you wish to construct a new database, you can see all of the commands that we used for building the PICRUSt2 database [here](https://github.com/picrust/picrust2/wiki/Updating-the-PICRUSt2-database).

## Output

If you have used the default running PICRUSt2 pipeline, you'll have several key output files:
- Folders containing KO and EC number abundance predictions per sample (`KO_metagenome_out/pred_metagenome_unstrat.tsv.gz` and `EC_metagenome_out/pred_metagenome_unstrat.tsv.gz`)
- A folder containing predicted MetaCyc pathway abundances and coverages per sample (`pathways_out/path_abun_unstrat.tsv.gz`)

You can see full details of all PICRUSt2 output, including what is produced by each step in the analysis pipeline [here](https://github.com/picrust/picrust2/wiki/Standard-PICRUSt2-output).

## Analysis of PICRUSt2 output

You can essentially treat these as you would any other microbiome feature table (like your results based on taxonomy within the samples), but this remains a bit of an open question. Some things that users are often interested in are:
- Which taxa are predicted to contribute to a function within different samples 
- Whether predicted functional abundance profiles differ between samples from different treatments
- Whether the predicted abundance of certain functions differs between samples from different treatments

Some potentially useful tools for this further analysis are (note that we are not involved in the development/maintenance of these tools unless noted):
- [ggpicrust2](https://github.com/cafferychen777/ggpicrust2) - a comprehensive package for analysing PICRUSt2 output
- [JarrVis](https://github.com/dhwanidesai/JarrVis) - for making sankey diagrams to visualise the taxa that contribute to different functions within different sample groupings (you can see an example of it being used for analysis of PICRUSt2 output [here](https://github.com/dhwanidesai/JarrVis/wiki/Reanalysis-of-functions-predicted-from-16S-amplicon-sequence-data-in-a-time-series-%E2%80%93-sea-water-samples-(Raes-et-al.,-2022)) (developed/maintained by a past member of the Langille lab)
- [FuncDiv](https://academic.oup.com/bioinformatics/article/39/1/btac809/6909011?login=true) - R package for calculating the diversity of taxa that contribute to different functions (developed/maintained by Gavin Douglas, main developer of PICRUSt2 - although no longer involved in development/maintenance - and a past member of the Langille lab)
- [Microbiome Helper 2](https://github.com/LangilleLab/microbiome_helper/wiki/Home-%E2%80%90-Microbiome-Helper-2) - this is currently a work in progress, but we plan to have some complete tutorials for the bioinformatic and statistical analysis of microbiome data, including PICRUSt2 output (developed/maintained by us in the Langille lab)
- [WHAM!](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-018-4870-z) - designed for visualisation of taxa/functions within metagenomic data but could also be used with taxa within samples along with PICRUSt2 output
- [BURRITO](https://borenstein-lab.github.io/burrito/) - visualisation tool for exploring links between taxonomy and function within microbiome data
- [MetaViz](https://epiviz.github.io/metaviz/) - another tool designed for visualisation and analysis of metagenomic sequencing data, but may work for PICRUSt2 output

