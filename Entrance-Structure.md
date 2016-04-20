_elementr/structures.py

# LensStructure

Abstract class for objects defining XZ distribution of capillaries at the lens entrance.
**Capillary radius** for the whole simulation is defined within this class.

Predefined structures are avaiable:

## HexStructure(self, rIn=0.005, wall=0.005, nx_capillary=5, ny_bundle=3)

* **rIn**  - capillary radius
* **wall** - distance between neighboring capillaries is equal to rIn + wall
* **ny_bundle** - number of bundles in the structure's diagonal
* **nx_capillary** - number of capillaries in one bundle's diagonal

Using all default values You can do:

    In [10]: from elements import structures as es

    In [11]: xhs = es.HexStructure()

    In [12]: xhs.plot()

[[png/default-lens-structure.png]]

To change structure parameters use _keyword arguments_:

    In [13]: hxs = es.HexStructure(ny_bundle=7)

    In [14]: hxs.plot()
    Number of entrance channels: 703

[[png/hex-structure-ny-7.png]]