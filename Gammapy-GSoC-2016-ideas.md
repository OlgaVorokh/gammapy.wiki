# GSoC 2016 with Gammapy?

[Gammapy](https://gammapy.readthedocs.org/en/latest/) is a community-developed,
open-source Python package for gamma-ray astronomy. You can read more about it
[here](https://gammapy.readthedocs.org/en/latest/about.html).

For [Google summer of code
(GSoC)](https://developers.google.com/open-source/gsoc/) 2016 we are looking for
students with scientific Python skills (Python, Numpy, Scipy, Astropy) and / or
web development skills (HTML, CSS, JavaScript,
[Flask](http://flask.pocoo.org/)). For some (but not all) of the projects we'd
like to do a background in astronomy or data analysis or statistics is required.

You should be generally interested in gamma-ray astronomy, data analysis and
visualisation, and good at remote collaboration (we use weekly or bi-weekly
Google hangouts and otherwise Github, Slack and email). Also, we're trying to
produce production-quality code in Gammapy. That means that just implementing
the core functionality is only part of the job. You have to be willing to spend
a lot of time on writing tests, documentation and going through code review
iterations before your pull requests are merged.

Please read over this page, and if one of those project ideas sounds interesting
to you, email [Christoph](https://github.com/cdeil) or the [Gammapy mailing
list](https://groups.google.com/forum/#!forum/gammapy).

Note that Gammapy is a very young project, and there's a lot to do, so other
projects besides the ones mentioned below are possible if you contact us early
and start the conversation about what your interested and skills are.


# Mentoring

For [Google summer of code
(GSoC)](https://developers.google.com/open-source/gsoc/) 2015 we had one
student, [Manuel](https://github.com/mapazarr), working on observation handling
and background modeling (see [summary blog
post](http://mapaz-gsoc2015-blog.blogspot.de/)) under the Astropy / PSF (Python
software foundation) org. In the meantime the Gammapy project has grown (see
stats on [OpenHub](https://www.openhub.net/p/gammapy)) and we've organised a
workshop, [PyGamma15]((http://gammapy.github.io/PyGamma15/))in November 2015 in
Heidelberg, Germany.

For GSoC 2016, we'd like to participate again, and have capacity to mentor two
students. [Christoph](https://github.com/cdeil) and
[Johannes](https://github.com/joleroi) are available as mentors, and depending
on the number of applications and the projects chosen, also
[Axel](https://github.com/adonath) and others.

It's not clear yet if for GSoC we'll be part of the Astropy / PSF org again, or,
if their application as a mentoring org is successful, under the [OpenAstronomy
org](https://github.com/OpenAstronomy/openastronomy/wiki/Organizations).

# Data analysis projects

The following parts of Gammapy need work and are suitable for a GSoC project
(i.e. reasonably self-contained, data structures and algorithms to implement
more or less clear):

* [Sky regions](https://gammapy.readthedocs.org/en/latest/region/index.html)
* [Source detection](https://gammapy.readthedocs.org/en/latest/detect/index.html)
* [Image processing](https://gammapy.readthedocs.org/en/latest/image/index.html)
* [Fermi high-energy data analysis](http://fermi.gsfc.nasa.gov/ssc/)

Depending on the project chosen, you should have basic skills and interest to learn more 
in the following areas:

* Coding: Scientific Python (Python, Numpy, Scipy, Astropy)
* Some astronomy (e.g. sky coordinates) skills and algorithms (e.g. image analysis) skills needed, depending on project ... it helps if you're an Astronomy or physics or signal processing
student.

# Web app projects

To browse and analyse the gamma-ray data currently we mostly use command line
tools or write Python scripts that generate one or several plots. We would like
to have web apps that allow for quicker and more interactive data browsing and
analysis.

Depending on the project chosen, this requires
* writing Python in the back end
* writing HTML and Javascript in the front end
* much less astronomy or algorithms skills / interest than the data analysis projects.

On the more Python-heavy side, we've started writing a [source catalog browser](https://github.com/gammapy/gammapy/tree/master/gammapy/scripts/catalog_browser)
as well as a lower-level [data
browser](https://github.com/gammapy/gammapy/tree/master/gammapy/scripts/data_browser)
using [Flask](http://flask.pocoo.org/). Those two need a lot of work and we'd
like to add more, e.g. a high-level analysis result web page, kind of a
dashboard that will display all the relevant analysis results and maybe even be
able to launch further Gammapy analyses in Python via the web interface.
For data visualisation we're currently creating static [matplotlib](http://matplotlib.org/)
images and displaying those as PNGs. This should be replaced by interactive
images and plots using [Bokeh](http://bokeh.pydata.org/en/latest/) or
astronomical web image viewers such as [JS9](https://github.com/ericmandel/js9)
or [Aladin Lite](http://aladin.u-strasbg.fr/AladinLite/).
Setting up tests for these web apps (using Flask test or Selenium) would
also be highly valuable.

If you're more interested in frontend web development, one thing we'd like to
build is a web page that let's gamma-ray astronomer and the general public
browse gamma-ray images, spectra and catalog data. The input data would be the
[HESS survey images and
catalog](https://www.mpi-hd.mpg.de/hfm/HESS/pages/home/som/2016/01/) (will be
release soon) as well as the [Fermi
catalogs](http://fermi.gsfc.nasa.gov/ssc/data/access/lat/4yr_catalog/) and
[images](http://cdeil.github.io/slippy-astro-images/leaflet/) as well as other
relevant astronomy catalogs
([SNRCat](http://www.physics.umanitoba.ca/snr/SNRcat/)) and combine them into a
modern web page to browse all the data. Similar to
[TeVCat](http://tevcat.uchicago.edu/), but with more data and better data
visualisation. The work required to create this would be HTML / Javascript on
the frontend, and some Python scripting on the backend.
