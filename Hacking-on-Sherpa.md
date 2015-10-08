# What is this page?

On this page we gather commands / tips to hack on Sherpa.

* Use conda: http://conda.pydata.org/docs/
* Sherpa install instructions: https://github.com/sherpa/sherpa/blob/master/README.md

Sherpa is now open source and open development on Github:
https://github.com/sherpa/sherpa

Gammapy uses Sherpa for modeling / fitting, so sometimes as a Gammapy developer it's useful to be able to hack on Sherpa, specifically in cases where something cannot easily be implemented on top of Sherpa, but requires a change in Sherpa itself.

Getting started with Sherpa development can be tricky because it has a lot of C / C++ / Fortran extensions and a quite complicated distutils / autotools build.

## One-time setup

This will set up a Conda environment called `sherpa-dev`:

    $ conda config --add channels https://conda.binstar.org/sherpa
    $ conda install sherpa
    $ conda create -n sherpa-dev sherpa ipython-notebook matplotlib astropy
    $ git clone 

You can have other Conda environents with Sherpa, e.g. a separate "production" environment called `sherpa` or `sherpa-stable` for science analyses.

## Hack on Sherpa

    $ source activate sherpa-dev
    $ which sherpa
    $ sherpa_test
    $ which python
    $ python -c 'import sherpa; sherpa.test()'
    $ source deactivate

## Build and test

As of now (tried 2015-10-08) the Sherpa master version just works with Macports Python 2.7 for me:

    $ python2.7 setup.py install --user
    $ cd /tmp
    $ sherpa_test
