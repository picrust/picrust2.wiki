This tutorial will guide you through using PICRUSt2 on a practice dataset. 
First, login into the server called vulcan and enter the password given in class when prompted:

    ssh workshop@vulcan.pharmacology.dal.ca

Since everyone is logging in with the same account you need to make a directory just for your work. Replace <your_name> with your first or last name (no spaces please):

    mkdir <your_name>

Now move into your newly created directory:

    cd <your_name>

PICRUSt2 has already been installed, but you need to activate it before we can start to use it:

    conda activate picrust2

Now copy the tutorial files that we will be working with to your directory:

    cp ~/files/* ./

Lets see those files listed now:

    ls

You will see three files listed:

* metadata.tsv
* seqs.fna
* table.biom

Lets look at each of these. First lets browse the metadata file using the simple text viewer `less`:

    less metadata.tsv

With `less` you can go back to the terminal by typing `q`.
This file contains the names of each of your samples within the first column and then other metadata about those samples in the other columns. Since these samples were collected from different mammals that is the metadata shown for each sample. How many samples are there?

Ok, lets quickly look at the sequences. Note you can browse each by using up and down arrow keys or by typing the space bar.

    less seqs.fna

