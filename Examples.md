* [Single Capillary](#single-capillary)
* [Mutliple Capillaries](#multiple-capillaries)
* [Focal Spot Beam Manipulations](#focal-spot-manipulations)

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

### Focal Spot Manipulations
## Single slit simulation

Assuming Your `/example_lens` folder contains files generated in the [previous example](#hexagonal-structure) You can now perform beam operations related to object interactions, here we will show how to imitade single slit experiment (in the XCAMPO terms, not the particle-wave duality experiment).

We begin by loading the beam and displaying at the focal spot:


    In [1]: from utils import beam as ub
    In [2]: from utils import plotter as up
    In [3]: beam = ub.load_beam('example_lens')
    In [4]: bp = up.BeamPlotter(beam)
    In [5]: bp.show(155)

[[png/example_103_fs_full.png]]

**BeamPlotter** can show photons at any position, but inside the **beam** container they are still at the lens exit. We need to propagate them to the focal spot:

    # Takes beam 'by reference' and doesn't return anything
    In [6]: ub.move_beam_to(beam, 155)

Now all of the photons' y-position is equal to 155 which is the focal spot for the lens used here. Now using numpy array manipulations it is possible to to remove photons with conditions regarding their XZ positions:

    # Get indices of photons between -0.06 and 0.06 mm in the x-direction
    In [7]: ids = (beam.x > -0.06) & (beam.x < 0.06)
    # Copy related photons to a separate Beam container
    In [8]: ceam = ub.copy_by_index(beam, ids)
    # Create another BeamPlotter instance with the new Beam (named ceam)
    In [9]: cp = up.BeamPlotter(ceam)
    # Display at the focal spot
    In [10]: cp.show(155)

[[png/example_103_fs_cut.png]]

    # And at the default detector position (170mm)
    In [11]: cp.show(170)

[[png/example_103_fs_cut_end.png]]

Image sharpening in the z-direction begin to appear. For hints on how to create more complex configurations see this **[main.py](https://github.com/PanTomaszRoszczynialski/xrt-pollycapillary/blob/923e07f64f8d7db983a33ee3d8a2d586ebcb5df3/main.py#L92)** file, which was used to produce this animation:

![Focal spot wire passage](https://raw.githubusercontent.com/PanTomaszRoszczynialski/xrt-pollycapillary/923e07f64f8d7db983a33ee3d8a2d586ebcb5df3/gif/wire_passage.gif)