# What is this?

pointlike is a package for Fermi-LAT likelihood analysis by [Toby Burnett](https://github.com/tburnett).

* This is a quick overview: http://joshualande.com/pointlike-fitting-package/
* There's more information here:  https://github.com/tburnett/Fermi-LAT

## Installation

pointlike isn't available on Github yet.

For now, this is the way to install it:

1. Use installer at  https://www.slac.stanford.edu/exp/glast/wb/test/ to get ST and pointlike (a 2 GB download that contains source and binaries, takes ~ 30 min on a very fast network).

2. To set up ST and pointlike use this:

```
export GLAST=/Users/deil/software/Glast/
export GLAST_EXT=/Users/deil/software/GlastExternals/
export BASE_DIR=/Users/deil/software/Glast/ScienceTools-10-00-05/
export INST_DIR=$BASE_DIR
source $GLAST/ScienceTools-10-00-05/bin/mountainlion-x86_64-64bit-gcc44-Optimized/_setup.sh
```

3. To check if the installation is OK, try this:

```
$GLAST_EXT/python/2.7.2-gl4/bin/python -c 'import skymaps'
$GLAST_EXT/python/2.7.2-gl4/bin/python -c 'import skymaps; skymaps.SkyDir()'
```

## Getting started

To learn start reading here: https://github.com/tburnett/Fermi-LAT/blob/master/pointlike_document/user.ipynb

TODO: how to get an example dataset and run a first analysis.

