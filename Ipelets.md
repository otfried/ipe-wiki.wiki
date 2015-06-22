#Ipelets#

The Ipe distribution already includes a few Ipelets (such as *Insert
image* and *Align*) that are essential for using Ipe.  Here are other
Ipelets that you may wish to install.

* [Point matching and free space
  diagram](http://www.inf.fu-berlin.de/inst/ag-ti/people/rote/Software/ipelets.html)
  (by Guenter Rote)

* [Ipelets providing access to many CGAL
  functions](http://www.cgal.org/Pkg/Ipelets)

* **qvoronoi** is an Ipelet to compute Voronoi diagrams, Order-2 and
    Order-3 Voronoi diagrams, Delaunay triangulations, and
    Furthest-point Voronoi diagrams. You can select marks and path
    objects (but only the vertices of the path are considered). The
    sources for this ipelet are already in the Ipe distribution (in
    *src/ipelets/qvoronoi*), but are not compiled by default because
    you need to have the [*qhull* library](http://www.qhull.org). The
    Windows binary distribution already contains this Ipelet.  Under
    Ubuntu, just install the package libqhull-dev, go into directory
    *src/ipelets/qvoronoi* of the Ipe distribution, call *make
    IPEPREFIX=/usr/local*, and copy the resulting file
    *build/ipelets/qvoronoi.so* as well as *src/ipelets/qvoronoi.lua*
    into your Ipelet directory (usually *~/.ipe/ipelets*)

* [Plot functions, create parametric plots](http://www6.svsu.edu/~jhlavace/ipeplots/ipeplots.tar.bz2), the [manual](http://www6.svsu.edu/~jhlavace/ipeplots/manual.pdf) is separately available at.  An [older fork](https://github.com/zhengdao/ipelets/raw/master/plot.lua) (that uses # of samples and cubic splines) has now been incorporated into the main release.
* [Insert PDF/EPS/IPE pictures](https://github.com/zhengdao/ipelets/raw/master/epspdfipe.lua)
* [Making presentation boxes](<https://github.com/zhengdao/ipelets/raw/master/presentation.lua).  There is an [example](Home/attachment/Boxes-2.pdf).  The [Graph Ipelet](Graph_Ipelet) (see below) comes with a new version of the presentation ipelet.
* The [Graph Ipelet](Graph_Ipelet) helps when drawing graphs: you can move vertices (and edges will follow) or shorten edges (such that arrow heads touch vertex disks).
* The [GML Exporter](https://github.com/marcelrad/ipelet_gml_exporter) exports a graph to gml format. This Ipelet handles graphs similar to the [Graph Ipelet](Graph_Ipelet).
* The [Pagenumbers Ipelet](Pagenumbers_Ipelet) provides some page numbering features that are not covered by the built in page numbering mechanism of Ipe.
* The [Decorator Ipelet](Decorator_Ipelet) lets you decorate your objects.