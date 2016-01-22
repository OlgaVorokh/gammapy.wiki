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

# Web data visualisation projects

If you know HTML, Javascript and Python web development (currently we're using
Flask) and are interested in building tools for scientific data visualisation,
exploration and interactive analysis, we need you! There's a few web apps we
need to browse our gamma-ray data and analysis results, and also more mundane
things as a low-level data browser for data quality control.

It's not clear yet which technologies to choose here. Options are Flask or
Django as well as Bokeh in the Backend. For the frontend I don't know ... maybe
Angular? There will probably also be astro-specific JS packages like
[JS9](https://github.com/ericmandel/js9) or
[visiomatic](https://github.com/astromatic/visiomatic) or
[wcsjs](https://github.com/astrojs/wcsjs).

For this you don't need an astronomy background or gamma-ray astronomy knowledge
(this is what we have), but you should be motivated to build web apps for
astronomers or even to use them yourself to get some knowledge about gamma-ray
astronomy.
