Gammapy is a very young and unfinished package ... there's a lot to do and as briefly advertised [here](https://github.com/astropy/astropy/wiki/Google-Summer-of-Code-2015-Project-Ideas#contribute-gamma-ray-data-analysis-methods-to-gammapy) we offer three different projects for GSoC 2015:

* source detection
* spectra
* background modeling

If you're interested please email [Christoph Deil](https://github.com/cdeil) ... here's some basic description and reference papers on the methods we'd like to see implemented.

# Source detection

The [gammapy.detect](https://gammapy.readthedocs.org/en/latest/detect/index.html) package currently already contains the [Stewart (2009)](http://adsabs.harvard.edu/abs/2009A%26A...495..989S) source detection method and some first attempts to implement a wavelet and iterative source detection method.
These need to be finished and tests / docs / command line tool added to make them work for end-users.

You should be interested in image analysis and modeling / fitting as well as Poisson statistics.
Depending on your interest this project could be more on the image analysis / modeling / fitting side or the Poisson statistics side (extend [gammapy.stats](https://gammapy.readthedocs.org/en/latest/stats/index.html) with methods like [Rolke (2001)](http://adsabs.harvard.edu/abs/2001NIMPA.458..745R) or [Spengler (2015)](http://adsabs.harvard.edu/abs/2015APh....67...70S).

# Spectra

For [gammapy.spectra](https://gammapy.readthedocs.org/en/latest/spectrum/index.html) you would start by 
finishing the implementation of some basic container classes (counts spectrum, energy resolution, flux points). Then there's different options based on what you find interesting. E.g. you could implement forward-folding (see e.g. appendix A in [Piron (2001)](http://adsabs.harvard.edu/abs/2001A%26A...374..895P)) or unfolding methods (see e.g. [Albert (2007](http://adsabs.harvard.edu/abs/2007NIMPA.583..494A)) to reconstruct spectra or connect Gammapy to [naima](https://github.com/zblz/naima) to do likelihood fits with physical radiation models of gamma-ray data.

While most of your work would be to implement well-defined methods that any good coder could do, you should be interested in gamma-ray astronomy and actually run your code on real Fermi Large Area Telescope and simulated Cherenkov telescope array data.

# Background modeling

There is already a student that will apply to work on [gammapy.background](https://gammapy.readthedocs.org/en/latest/background/index.html) ... please pick a different one.

