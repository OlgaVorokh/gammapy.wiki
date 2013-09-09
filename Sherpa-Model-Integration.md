This is a short notice about the integration of models in Sherpa.
Currently it seems that models are **not** integrated in the pipeline
and we want to understand with a few simple examples when models are integrated
in Sherpa and when not.

In Sherpa there are different kinds (called ``dstype``) of dataspaces. These are:
``Data1D``, ``Data1DInt``, ``Data2D``, ``Data2DInt``, ``DataARF``, ``DataIMG``, ``DataIMGInt``,
``DataPHA`` and ``DataRMF``. The naming suggests that some of them integrate the models and some don't.


### 1D Dataspace
We create a ``dataspace1d`` and check its default type: 
```python
dataspace1D(0, 10)
get_data()
<Data1DInt data set instance 'dataspace1d'>
```
It seems to be a dataspace which inegrates. To check we set a normalized Gaussian model in the middle, with a FWHM of one pixel:

```python
set_model(normgauss1d.gauss)
gauss.pos = 5
gauss.fwhm = 1
gauss.ampl = 1
```
We calculate the sum of the model pixels:

```python
calc_model_sum()
1.0
```

The result is correct. Now we change the ``dstype`` of dataspace to ``Data1D`` and check again the
sum of pixels:

```python
dataspace1d(0, 10, dstype=Data1D)
calc_model_sum()
1.0568956079149954
```

This time the model is not integrated, resulting in an incorrect value of the integral. But all in all the behaviour is as expected.

### 2D Dataspace
We create a ``dataspace2d`` and check its default type:

```python
dataspace2D((10, 10))
get_data()
<DataIMG data set instance 'dataspace2d'>
```
Again we set a small Gaussian model in the middle:

```python
set_model(normgauss2d.gauss)
gauss.xpos = 5
gauss.ypos = 5
gauss.fwhm = 1
gauss.ampl = 1
```
And check the model sum:

```python
calc_model_sum2d()
1.1170283260300071
```
The sum of the pixels does not correspond to the integral. We change the ``dstype`` of the workspace to ``DataIMGInt``:
```python
dataspace2d((10, 10), dstype=DataIMGInt)
calc_model_sum2d()
ValueError: model evaluation failed
```
The same happends when ``dstype`` is set to ``Data2DInt``. A short test revealed that it works e.g. with a
`polynom2d` model, which can be integrated analytically. 

**Note:**
After contacting the Sherpa Help Desk it turned out that this seems to be a bug, which will be fixed at the earliest with the new Ciao release in December.

# PSF Computation and Convolution
To find out how the PSF is handled in Sherpa, we consider a test case with a point source and a Gaussian PSF
model. Interesting questions are again, if the PSF is integrated over the bins and if the position of the point source is maybe shifted due to the PSF convolution.
 

