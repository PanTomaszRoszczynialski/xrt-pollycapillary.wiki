# Displaying generated photons

Assuming that there are *.csv files genereted with this module in the directory `example_lens/`, You can do:

    In [3]: from utils import beam as ub
    # No trailing slash
    In [4]: beam = ub.load_beam('example_lens')
    In [5]: from utils import plotter as up
    In [6]: bp = up.BeamPlotter(beam)
    In [7]: bp.show(140)

[[png/screen_at_140.png]]

Position of the screen (detector) can be chosen as a `BeamPlotter.show()` argument:

    In [9]: bp.show(155)

[[png/screen_at_155.png]]

    In [10]: bp.show(170)

[[png/screen_at_170.png]]
