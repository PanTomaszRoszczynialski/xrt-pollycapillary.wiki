Main job of the source is the control of photons properties distributions. Avaiable properties are:

* [Source Creation](#source-creation)
* [Direction](#xz-direction-distribution)
* [Size](#xz-source-size)
* [XYZ Position](#xyz-position)

To generate examples in this article we will use **FitGeometricTest** class created as a wrapper for **FitGeometricSource** which is used to shine directly into the capillaries. Test class is a source placed at (0, 0, 0) position, capable of shining photons with _flat_ distributions in any **direction** by using `test.shine(_direction_)`. See examples below.

### Source Creation

For example let's use the source to shine in multiple directions:


    In [1]: from utils import beam as ub
    In [2]: from utils import plotter as up
    In [3]: import numpy as np
    In [4]: from elements import sources as so
    # Prepare empty beam container
    In [5]: beam = ub.empty_beam()

    # Create source testing object
    # By default source is in the position (0, 0, 0)
    In [6]: source = so.FitGeometricTest()

    # Shine in 10 directions placed on half of a circle
    In [7]: for it in range(10):
       ...:     direction = [5.0 * np.sin(0.314 * it), 1.0, 5.0 * np.cos(0.314 * it)]
       ...:     beam.concatenate(source.shine(direction))

    # Show photons 1.5mm from the source
    In [8]: bp = up.BeamPlotter(beam)
    In [9]: bp.show(1.5)

[[png/fit-source-101.png]]

    # And 5mm from the source
    In [10]: bp.show(5)

[[png/fit-source-102.png]]

## XZ Direction distribution

To see how direction distribution works You can use **set_dxprime** and **set_dzprime** functions for each directions (XZ), for example:

    In [22]: source = so.FitGeometricTest()
    In [23]: source.set_dx_prime(0.01)
    # Shine straight into the camera
    In [24]: beam = source.shine([0, 1, 0])
    In [25]: bp = up.BeamPlotter(beam)
    # Set constant limits to see beam divergence
    In [26]: bp.set_limits([-2.5 , 2.5])
    # View beam 1mm from the source
    In [27]: bp.show(1)

[[png/fit-source-103.png]]

    # And 10mm from the source
    In [28]: bp.show(10)

[[png/fit-source-104.png]]

## XZ Source size

(For setups with multiple capillaries and fitted source those setting are automatically adjusted to fit capillaries entrance radius)

Source size can be controlled in the same manner with **set_dx** and **set_dz** functions:

    In [32]: source = so.FitGeometricTest()
    In [33]: source.set_dz(0.5)
    In [34]: beam = source.shine([0, 1, 0])
    In [35]: bp = up.BeamPlotter(beam)
    # View beam 1mm from the source
    In [37]: bp.show(1)

[[png/fit-source-105.png]]

    In [43]: source.set_dz(0.1)
    In [44]: beam = source.shine([0, 1, 0])
    In [45]: bp = up.BeamPlotter(beam)
    # View beam 1mm from the source
    In [47]: bp.show(1)

[[png/fit-source-106.png]]

## XYZ Position

For **FitGeometricSource** You only need to set the y-position. X and Z will be automatically calculated within the **shine()** function.
We can set a 3 dimensional source origin point, around which photons are distributed. Let's try to use this property:

    In [52]: source = so.FitGeometricTest()
    # [X, Y, Z], each value is in millimeteres
    In [53]: source.set_source_position([0, 0, 0])
    In [54]: beam = source.shine([5, 1, 5])
    In [55]: source.set_source_position([0, 2, 0])
    In [56]: beam.concatenate(source.shine([0, 1, -1]))
    In [57]: bp = up.BeamPlotter(beam)
    In [58]: beam = source.shine([0, 1, -1])
    # View beam 1mm from the source
    In [59]: bp.show(1)