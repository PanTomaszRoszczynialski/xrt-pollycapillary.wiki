## Single capillary

To define a complex capillary shape, You need to create a [Lens](Lens) object, in which relation between capillary position and its curvature is situated. 

So if You want to create a capillary with starting position in XZ plane at (1mm, 1mm) with 0.3mm entrance radius, You should prepare Your **main.py** like in [here](https://github.com/PanTomaszRoszczynialski/xrt-pollycapillary/blob/bd170adb3b6496807aa193683d2c2c62a5f7c8fe/main.py#L21). 

After that You can simpy view the results as described in [this](view-beam) part of the wiki. 

    In [1]: from utils import beam as ub
    In [2]: from utils import plotter as up
    In [3]: beam = ub.load_beam('example_lens')
    In [4]: bp = up.BeamPlotter(beam)
    In [5]: bp.show(140)

[[png/singular_at_140.png]]

Clearly in the above image not enough photons were send through the capillary to get a clear and well avaraged picture. It is highly recommended to experiment with the **set_nrays** and **set_repeats** methods to get a properly tuned number of photons.
