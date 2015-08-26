## Tutorial ##
This series of screencast will guide you to generate a mesh of the Great Barrier Reef (Australia) continental shelf using [QGIS](http://qgis.org) and [GMSH](http://geuz.org/gmsh). No previous knoledge of those softwares is required but both are supposed to be installed as well as the [qgis gmsh plugin](https://github.com/ccorail/qgis-gmsh).

### 1. Coastlines ###
The first step is to obtain the coastlines. They are extracted from the [GSHHG](http://www.soest.hawaii.edu/pwessel/gshhg/) database. The shape files used in this tutorial can be downloaded from this [direct link](http://www.soest.hawaii.edu/pwessel/gshhg/gshhg-shp-2.3.4.zip).  

[![Coastlines screencast](http://img.youtube.com/vi/qu67lC54B_8/maxresdefault.jpg)](http://youtube.com/embed/qu67lC54B_8)
(Click on the picture to start the youtube video.)

### 2. Shelf break ###
The continental shelf break contitutes the eastern boundary of the domain. The bathymetry is extracted from the [ETOPO1](https://www.ngdc.noaa.gov/mgg/global/global.html) database. The netcdf file used in this tutorial can be downloaded from this [direct link](https://www.ngdc.noaa.gov/mgg/global/relief/ETOPO1/data/ice_surface/grid_registered/netcdf/ETOPO1_Ice_g_gmt4.grd.gz). The shelf break, chosen as the 200m isobath, is obtain with QGIS.

[![Coastlines screencast](http://img.youtube.com/vi/AMK4SkkNlJQ/maxresdefault.jpg)](http://youtube.com/embed/AMK4SkkNlJQ)
(Click on the picture to start the youtube video.)

### 3. External Boundary ###
We close the the domain on the nothern and southern boundary and we add physical tags that will transfered to the final mesh and can be used to define the boundary conditions.

[![External boundary screencast](http://img.youtube.com/vi/pDYHYZO-aNE/maxresdefault.jpg)](http://youtube.com/embed/pDYHYZO-aNE)
(Click on the picture to start the youtube video.)