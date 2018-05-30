This page lists instructions on how to install the pre-requisites for PICRUSt2.

All of these tools need to be installed before [PICRUSt2 installation](https://github.com/picrust/picrust2/wiki/Installation)

**_Commands below are assuming that you are working in a Linux environment._**

## Setting up your PATH

It is presumed that you have a "bin" directory within your home directory (e.g. "~/bin") and this directory is within your PATH environment variable. If you don't have this, then go Google it now.

## papara installation
```
cd
wget -qO- https://sco.h-its.org/exelixis/resource/download/software/papara_nt-2.5-source.tar.gz | tar xvz
cd papara_nt-2.5
sh build_papara2.sh
ln -s ~/papara_nt-2.5/papara ~/bin/
```

## epa-ng installation

```
cd
git clone --recursive https://github.com/Pbdas/epa.git
cd epa
make
ln -s ~/epa/bin/epa-ng ~/bin/
```
*Note: if the make command fails then you likely need to install various packages for compilation:
`sudo apt-get install autotools-dev libtool flex bison cmake automake autoconf`

## gappa installation
```
git clone --recursive https://github.com/lczech/gappa.git
cd gappa
make
ln -s ~/gappa/bin/gappa ~/bin/
```

## conda installation
The most up-to-date instructions are here:
https://conda.io/docs/user-guide/install/linux.html

However for the impatient you can do the following:
```
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
(follow on-screen instructions when prompted,"enter", "yes", "yes")
```

All done! You can continue with the rest of the [PICRUSt2 installation](https://github.com/picrust/picrust2/wiki/Installation)