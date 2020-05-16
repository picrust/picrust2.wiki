If the q2-picrust2 plugin cannot be installed with conda (likely due to mysterious incompatibility errors) then you can try installing it manually instead.

First, install QIIME 2 and activate the environment, such as `qiime2-2019.10`.

Next, install the latest version of PICRUSt2 (see installation side-bar for more install options):
```
conda install -c bioconda -c conda-forge picrust2
```

Next, download and install the q2-picrust2 plugin:
```
git clone https://github.com/gavinmdouglas/q2-picrust2.git
cd q2-picrust2/
pip install -e .
```

Lastly, refresh the QIIME 2 cache:
```
qiime dev refresh-cache
```

If the installation worked you should see a description of the plugin when you run:
```
qiime picrust2 --help
```

