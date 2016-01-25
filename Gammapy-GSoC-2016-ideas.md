# GSoC 2016 with Gammapy?

[Gammapy](https://gammapy.readthedocs.org/en/latest/) is a community-developed,
open-source Python package for gamma-ray astronomy. You can read more about it
[here](https://gammapy.readthedocs.org/en/latest/about.html).

For the [Google summer of code
(GSoC)](https://developers.google.com/open-source/gsoc/) 2015 we had one
student, [Manuel](https://github.com/mapazarr). He worked on observation
handling and background modeling (see [summary blog
post](http://mapaz-gsoc2015-blog.blogspot.de/)) under the Astropy / PSF (Python
software foundation) org. In the meantime the Gammapy project has grown (see
stats on [OpenHub](https://www.openhub.net/p/gammapy)) and we have organised a
workshop, [PyGamma15]((http://gammapy.github.io/PyGamma15/)) in November 2015
in Heidelberg, Germany.

For the [Google summer of code
(GSoC)](https://developers.google.com/open-source/gsoc/) 2016 we are looking
for up to two students with Python skills (Python, Numpy, Scipy, Astropy) and /
or web development skills (HTML, CSS, JavaScript,
[Flask](http://flask.pocoo.org/)). For some of the projects a background in
astronomy or data analysis / statistics is required.

You should be generally interested in gamma-ray astronomy, data analysis and
visualisation, and good at remote collaboration (we use weekly or bi-weekly
Google hangouts and otherwise Github, Slack and email). Also, we try to
produce production-quality code for Gammapy. That means that just implementing
the core functionality of a specfic project  is only part of the job. You have
to be willing to spend a lot of time on writing tests, documentation and going
 through code review iterations.

Please read over the following sections and if one of the project ideas
sounds interesting to you, email [Christoph](https://github.com/cdeil) or the
 [Gammapy mailing list](https://groups.google.com/forum/#!forum/gammapy).

Note that Gammapy is a very young project, and there is a lot to do, so other
projects besides the ones mentioned below are welcome if you contact us early
and tell us what your interests and skills are.

# Data analysis projects

The following parts of Gammapy need work and are suitable for a GSoC project
(i.e. reasonably self-contained, data structures and algorithms to implement
more or less clear):

* [Sky regions](https://gammapy.readthedocs.org/en/latest/region/index.html)
* [Source detection](https://gammapy.readthedocs.org/en/latest/detect/index.html)
* [Image processing](https://gammapy.readthedocs.org/en/latest/image/index.html)
* [Fermi high-energy data analysis](http://fermi.gsfc.nasa.gov/ssc/)

Depending on the project, you should have basic skills and interest to learn
more in the following areas:

* Python (Numpy, Scipy, Astropy)
* Astronomy (sky coordinates, image analysis, signal processing)

# Web app projects

To browse and analyse gamma-ray data we currently use command line
tools or write Python scripts that generate one or several plots. We would like
to have web apps that allow for quicker and more interactive data browsing and
analysis.

Web app projects require much less astronomy or algorithms skills / interest
 than the data analysis projects. They rather require

* Writing Python in the back end
* Writing HTML and Javascript in the front end

On the more Python-heavy side, we have started writing a
[source catalog browser](https://github.com/gammapy/gammapy/tree/master/gammapy/scripts/catalog_browser)
as well as a lower-level [data browser](https://github.com/gammapy/gammapy/tree/master/gammapy/scripts/data_browser)
using [Flask](http://flask.pocoo.org/). Those two need a lot of work and
we would like to add more, e.g. a high-level analysis result web page, a kind
of dashboard  that will display all the relevant analysis results and maybe
even the ability to launch Gammapy analyses via a web interface.
For data visualisation we currently create static [matplotlib](http://matplotlib.org/)
images and display those as PNGs. This should be replaced by interactive
images and plots using [Bokeh](http://bokeh.pydata.org/en/latest/) or
astronomical web image viewers such as [JS9](https://github.com/ericmandel/js9)
or [Aladin Lite](http://aladin.u-strasbg.fr/AladinLite/).
Setting up tests for these web apps (using Flask test or Selenium) would
also be highly valuable.

If you are more interested in frontend web development, one thing we would
like to build is a web page that lets gamma-ray astronomer and the general
public browse gamma-ray images, spectra and catalog data. The input data
would be the [HESS survey images and catalog](https://www.mpi-hd.mpg.de/hfm/HESS/pages/home/som/2016/01/)
(released soon), the [Fermi catalogs](http://fermi.gsfc.nasa.gov/ssc/data/access/lat/4yr_catalog/) and
[images](http://cdeil.github.io/slippy-astro-images/leaflet/), as well as other
relevant astronomy catalogs ([SNRCat](http://www.physics.umanitoba.ca/snr/SNRcat/)).
An already existing  example is the [TeVCat](http://tevcat.uchicago.edu/),
but we would like to have more data and better data visualisation. 

# Mentors

* [Christoph](https://github.com/cdeil)
* [Johannes](https://github.com/joleroi)
* [Axel](https://github.com/adonath) 

It is still unclear if we will be part of the Astropy / PSF org again, or
under the [OpenAstronomy org](https://github.com/OpenAstronomy/openastronomy/wiki/Organizations),
given that their application as a mentoring org is successful.
