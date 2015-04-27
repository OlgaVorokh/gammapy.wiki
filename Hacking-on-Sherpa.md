Sherpa is now open source and open development on Github:
https://github.com/sherpa/sherpa

Gammapy uses Sherpa for modeling / fitting, so sometimes as a Gammapy developer it's useful to be able to hack on Sherpa, specifically in cases where something cannot easily be implemented on top of Sherpa, but requires a change in Sherpa itself.

Getting started with Sherpa development can be tricky because it has a lot of C / C++ / Fortran extensions and a quite complicated distutils / autotools build.

On this page we gather commands / tips to hack on Sherpa.

* Use conda: http://conda.pydata.org/docs/
* Sherpa install instructions: https://github.com/sherpa/sherpa/blob/master/README.md



    $ conda config --add channels https://conda.binstar.org/sherpa
    $ conda install sherpa

