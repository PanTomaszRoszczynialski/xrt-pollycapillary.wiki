* [Single Capillary](#single-capillary)
* [Mutliple Capillaries](#multiple-capillaries)

## Single capillary

To define a complex capillary shape, You need to create a [Lens](Lens) object, in which relation between capillary position and its curvature is situated. 

So if You want to create a capillary with starting position in XZ plane at (1mm, 1mm) with 0.1mm entrance radius, You should prepare Your **main.py** like in [here](https://github.com/PanTomaszRoszczynialski/xrt-pollycapillary/blob/cf42f79317be47f8ebee8d6557eb0d9c00b084c7/main.py#L21). Run simulation by:

    python mian.py

After that You can simpy view the results as described in [this](view-beam) part of the wiki. 

    In [1]: from utils import beam as ub
    In [2]: from utils import plotter as up
    In [3]: beam = ub.load_beam('example_lens')
    In [4]: bp = up.BeamPlotter(beam)
    In [5]: bp.show(140)

[[png/singular_at_140.png]]

Clearly in the above image not enough photons were send through the capillary to get a clear and well avaraged picture. It is highly recommended to experiment with the **set_nrays** and **set_repeats** methods to get a properly tuned number of photons.

## Multiple capillaries

### Hexagonal Structure

By changing couple of lines in the previous code, You can easli prepare a simulation of a lens with complex entrance structure. You can see the **main.py** file for that configuration [here](https://github.com/PanTomaszRoszczynialski/xrt-pollycapillary/blob/11d97354eff23980ea3a15c91c8e4a22a69042d5/main.py). To see what changed in that file since the previous example go [here](https://github.com/PanTomaszRoszczynialski/xrt-pollycapillary/commit/11d97354eff23980ea3a15c91c8e4a22a69042d5). You can try to view the beam while the simulation is running, and see for which capillaries any photons were generated:

[[png/example_102_part.png]]

And after the simulation is over:

[[png/example_102_full.png]]
