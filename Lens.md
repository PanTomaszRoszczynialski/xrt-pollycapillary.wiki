# PolyCurveLens
[[png/polycurve-bend-params.png]]
In this class path of every capillary is described by sixth degree polynomial derived from ray tangentiality conditions at **y1**, **ym**, and **y2** positions. There are two predefined versions _'A'_ and _'B'_ (see below).

## Example usage:
    In [16]: from lenses import polycapillary as lp

    In [17]: lens = lp.PolyCurveLens(version = 'B')
    version set to B

    In [18]: lens.structure.plot()
    Number of entrance channels: 133

Output should be:

[[png/default-lens-structure.png]]

## Version _'A'_ (15mm focus):
[[png/lens_a.png]]

## Version _'B'_ (2.5mm focus):
[[png/lens_b.png]]
