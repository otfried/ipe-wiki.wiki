# Ipelets

The Ipe distribution already includes a few Ipelets (such as *Insert
image* and *Align*) that are essential for using Ipe.  Here are other
Ipelets that you may wish to install.

* [GraphDrawing](/otfried/ipelets/tree/master/graphdrawing) can automatically lay out a graph.

* [IpePlots](/lahvak/ipeplots) is an ipelet to plot functions and to create parametric
    plots.  It comes with a manual.
 
* The [Graph Ipelet](/otfried/ipelets/tree/master/graph) helps when
  drawing graphs: you can move vertices (and edges will follow) or
  shorten edges (such that arrow heads touch vertex disks).
  (The vertex-moving ability is now already available in Ipe 7.2.5.)

* [Ipelets providing access to many CGAL
  functions](http://www.cgal.org/Pkg/CGALIpelets)

* [qvoronoi](QVoronoi) is an Ipelet to compute Voronoi diagrams, Order-2 and
    Order-3 Voronoi diagrams, Delaunay triangulations, and
    Furthest-point Voronoi diagrams. 

* [L1voronoi](https://github.com/postechDNN/postechDNN/tree/ipelet/dnn/IPELET/L1_voronoi) is an Ipelet to compute L1 (Manhattan) distance Voronoi diagram of point set.

* The [GML Exporter](/marcelrad/ipelet_gml_exporter)
  exports a graph to gml format. This Ipelet handles graphs similar to
  the [Graph Ipelet](/otfried/ipelets/tree/master/graph).

* [Point matching and free space
  diagram](http://www.mi.fu-berlin.de/inf/groups/ag-ti/software/ipelets.html)
  (by Günter Rote)

* An ipelet for making linear gradients was posted on the [mailing list](http://lists.science.uu.nl/pipermail/ipe-discuss/2015-July/001646.html)

* [Simplify](/phkindermann/ipe-simplify) is an Ipelet to remove points from a path while retaining the shape, for example to get a good approximate drawing of a hand-drawn path; it can also approximate paths by splines.

* [ipe2tikz](/QBobWatson/ipe2tikz) is an ipelet to export readable TikZ code from Ipe, taking advantage of the symbolic styling mechanisms available in both systems.

* [tangentline](/AndrewMartchenko/my-ipelets/tree/master/tangentlines) is an ipelet to draw tangent line segments between ellipses, arcs, circles and markers.


* [polyfillet](/AndrewMartchenko/my-ipelets/tree/master/polyfillet) is an ipelet to creates circular fillets in polylines or polygons

* [quickstyles](/andreschulz/ipe_quickstyles) is an ipelet that lets you quickly define and select styles using hotkeys

* [remove-empty-layers](/jonasc/ipelets) is an ipelet which removes all empty layers from the current page.

* [embedding visualizer](/lluisalemanypuig/ipe.embedviz) is an ipelet that can draw linear, circular and bipartite arrangements of graphs. In all three cases, it can calculate the number of crossings among all edges of the graphs and the sum of edge lengths.

* [ipe-copytools](/Marian-Braendle/ipe-copytools) implements 3 additional GUI tools to create linear patterns, circular patterns and patterns along paths.

* [ipe-lassotool](/Marian-Braendle/ipe-lassotool) implements a lasso selection tool in Ipe

* [ipe projections](https://github.com/Tomas38/ipe-projections) can make axonometric projections easy when creating simple 3D drawings

* The [UMD Ipelets](https://augustegezalyan.netlify.app/ipelets) ([source](https://github.com/Otcavo/Ipelets-Full-Library)) are a library of about 50 computational geometry constructions from the SoCG Media Expositions 2024–2026: polygon union, intersection and subtraction, Minkowski sums, polar bodies, Macbeath regions and floating bodies; Funk and Hilbert balls and spanning trees; quadtrees, trapezoidal maps, triangulation, onion peeling and beta skeletons; 16 neighborhood graphs (Gabriel, relative neighborhood, Urquhart, Yao, k-nearest and more); clustering (k-means, k-medoids, DBSCAN, HDBSCAN, mean shift, linkage); and fractals.

* [Generate image](/blovett80/pixel-creative-plugins/tree/main/ipe) inserts a picture from a text prompt into a drawing. It requires desktop Ipe, Python with Tk and a PixelDojo or PixelRouter API key. Live requests can incur charges.

The following ipelets were made at least partially obsolete by new functionality in Ipe 7.2.5:

* The [Decorator Ipelet](/otfried/ipelets/tree/master/decorator) lets
  you decorate your objects.

* The [Pagenumbers Ipelet](/otfried/ipelets/tree/master/pagenumbers)
  provides some page numbering features that are not covered by the
  built in page numbering mechanism of Ipe.
