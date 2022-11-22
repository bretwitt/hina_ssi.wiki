TaRO-SCM simulates the elasto-plastic behavior of soil based on the Bekker pressure-sinkage relation. The modified Bekker equation is used across nodes on a structured grid to compute the force on a contact geometry and the deformation of the soil. 

The following mechanics are expressed
* Shear stress (Traction)
* Normal stress / Vertical Load
* Deformation
* Slip-sinkage

Terrain is currently generated as:
* Sandbox (width, height, angle, scale)
* DEM (No support for vertex interpolation- yet)

The plugin also supports multi-threading for enumerating the triangles on the contact geometries.
