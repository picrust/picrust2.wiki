# This page is a work in progress!

PICRUSt2 aims to predict the functional content of microbial communities based on amplicon/marker gene sequences. Very simply, PICRUSt2 takes information about which microbes are present in a sample and predicts what these microbes might be doing. PICRUSt2 compares the marker gene sequences from a sample to known genomes from similar microbes in order to predict the genes that are likely present and what functions they might perform. The most common functions that we are trying to predict are enzymes ([**E**nzyme **C**ommission [EC] numbers](https://zymvol.com/2024/01/30/whats-an-ec-number-how-to-interpret-it/) or [KEGG orthologs](https://www.genome.jp/kegg/ko.html)). 

## Input

In order to use PICRUSt2 you will need some processed amplicon sequencing data:

**1. Representative sequences** - most commonly these are **A**mplicon **S**equence **V**ariants (ASVs) or **O**perational **T**axonomic **U**nits (OTUs) - in a fasta file. This should look something like this:

<img width="543" alt="Screenshot 2025-03-31 at 10 02 16 am" src="https://github.com/user-attachments/assets/05d77a5c-ecc2-4cea-9faf-df5ed5e179ab" />

**2. A feature table** containing the abundance of these sequences within your samples. This should look something like this:

<img width="520" alt="Screenshot 2025-03-31 at 10 08 03 am" src="https://github.com/user-attachments/assets/84cb9919-ba88-44e6-b668-fac3bf7ebba4" />

If you have your raw sequences in fastq format and haven't processed them yet, you are not ready to run PICRUSt2 yet. [QIIME2](https://qiime2.org/) contains many different options for processing your data, has well-documented tutorials, and has extensive support available through their [forum](https://forum.qiime2.org/). There are also other options for processing your data, but we recommend starting there and then coming back to PICRUSt2 when you are ready and have your representative sequences and feature table. 

## PICRUSt2 workflow

