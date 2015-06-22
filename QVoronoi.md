#QVoronoi ipelet#

**qvoronoi** is an Ipelet to compute Voronoi diagrams, Order-2 and
Order-3 Voronoi diagrams, Delaunay triangulations, and
Furthest-point Voronoi diagrams.

You can select marks and path objects (but only the vertices of the
path are considered). The sources for this ipelet are already in the
Ipe distribution (in *src/ipelets/qvoronoi*), but are not compiled by
default because you need to have the [*qhull*
library](http://www.qhull.org). 

The Windows binary distribution already contains this Ipelet.

Under Ubuntu, just install the package **libqhull-dev**, go into
directory *src/ipelets/qvoronoi* of the Ipe distribution, call 

    $ make IPEPREFIX=/usr/local

and copy the resulting file *build/ipelets/qvoronoi.so* as well as
*src/ipelets/qvoronoi.lua* into your Ipelet directory (usually
*~/.ipe/ipelets*)
