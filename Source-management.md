Main job of the source is the control of photons properties distributions. Avaiable properties are:

* Energy 
* Direction 
* Position

To generate examples in this article we will use **FitGeometricSource** class created for shining directly into the capillaries.

### XZ Position distribution

For example let's use the source to shine in multiple directions:


    In [1]: from utils import beam as ub
    In [2]: from utils import plotter as up
    In [3]: import numpy as np
    In [4]: from elements import sources as so
    In [5]: beam = ub.empty_beam()
    In [6]: source = so.FitGeometricTest()
    In [7]: for it in range(10):
       ...:     direction = [5.0 * np.sin(0.314 * it), 1.0, 5.0 * np.cos(0.314 * it)]
       ...:     beam.concatenate(source.shine(direction))
    In [8]: bp = up.BeamPlotter(beam)
    In [9]: bp.show(1.5)

[[png/fit-source-101.png]]

    In [10]: bp.show(5)

[[png/fir-source-102.png]]





