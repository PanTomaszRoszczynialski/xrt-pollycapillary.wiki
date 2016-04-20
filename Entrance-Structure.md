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