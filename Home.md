This Wiki is meant for Ipe users to contribute tips and tricks, and generally any kind of documentation on using Ipe.

[TOC]

#Downloading Ipe#

Binary Ipe packages are available for a number of platforms:

##Windows##

A Windows package for Ipe is on [Sourceforge](http://sourceforge.net/projects/ipe7/files/).

##Mac OSX##

A Mac OSX package for Ipe is on [Sourceforge](http://sourceforge.net/projects/ipe7/files/).

##Debian and Ubuntu##

Ipe is included in Debian and Ubuntu
and can be installed by saying *apt-get install ipe*.
(You may need to say *apt-get update* first to make sure you
get the latest version.)  
  
The  [Debian package for Ipe](http://packages.debian.org/src:ipe) is 
maintained by Steve Robbins.  The Ubuntu package is created from the Debian package by a Ubuntu packaging team.

##Fedora Core##

Ipe 6 is in Fedora Extras.  This means that 

    yum install ipe ipe-doc ipe-devel

should install Ipe 6 on your system.
  
The Fedora Core package for Ipe is maintained by Laurent Rineau.

##openSuse##

RPM packages for openSuse are available through the [openSUSE build service](http://software.opensuse.org/search)
or directly in this [repository](http://download.opensuse.org/repositories/home:/radomir_cernoch).
  
This package is maintained by Radomir Cernoch.

#Compiling and Installing Ipe#

##Windows##

##Linux##

On Ubuntu, do the following:

    # Download and untar the source package.
    # Edit ./src/config.mak, uncomment the line #IPEPREFIX  := /usr/local
    # Install the following:
      sudo apt-get install liblua5.2-dev libqt4-dev libcairo2-dev libturbojpeg libjpeg-turbo8-dev checkinstall
    # Due to a bug in the libturbojpeg package, execute a one-line fix:
      sudo ln -s /usr/lib/x86_64-linux-gnu/libturbojpeg.so.0.0.0 /usr/lib/x86_64-linux-gnu/libturbojpeg.so
    # cd to ./src
    # Run 'make'.
    # Run 'sudo checkinstall make install'.
    # Check the 'name' from 'src' to 'ipe7'.
    # Run 'sudo ldconfig'.
    # Add a menu item pointing to /usr/local/bin/ipe

On Fedora, do the following. Download and uncompress the file with the
source code (I will assume it is in the folder ipe). Then, type the
following commands. Commands started with # should be typed as root.

    # yum -y install cairo-devel qt-devel lua-devel gcc gcc-c++
    $ cd ipe/src
    (The following line uncomments the /usr/local IPEPREFIX in config.mak)
    $ sed -i "s/#IPEPREFIX\s*:=\s*\/usr\/local$/IPEPREFIX := \/usr\/local/" config.mak
    $ make
    # make install
    # echo /usr/local/lib/ >/etc/ld.so.conf.d/ipe7.conf
    # ldconfig
    $ ipe

On Archlinux, do the following (if you have yaourt installed):

    yaourt -S ipe --noconfirm

Done. In the future, when ipe is in community repository, then it would be possible to always do
    pacman -S ipe

Done. (This is not possible yet. So please vote for it to happen at http://aur.archlinux.org/packages.php?ID=7971

##Mac OSX##

See the instructions in the *install.txt* file in the source distribution 

.. or, using MacPorts, just do

    sudo port install ipe

(you may need to clean up files from a previous non-macports installation first)

#Frequently asked questions#

[Frequently Asked Questions](FAQ)

#Showcase#

##New features in Ipe 7##

* You can convert SVG images to Ipe format using **svgtoipe**.  (Example: [original SVG](http://tavmjong.free.fr/INKSCAPE/DRAWINGS/), [Ipe version](Home/attachment/Dragonfly.pdf), [PNG version](Home/attachment/Dragonfly.png).)

* Gradients: [spiral (Ipe)](Home/attachment/Spiral.pdf), [[img src=Spiral.png alt="spiral (png)"]], [ball (Ipe)](Home/attachment/Ball.pdf), [[img src=Ball.png alt="ball (png)"]]
* Clipping: [clip1 (Ipe)](Home/attachment/Clip1.pdf), [[img src=Clip1.png alt="clip1 (png)"]], [clip2 (Ipe)](Home/attachment/Clip2.pdf), [[img src=Clip2.png alt="clip2 (png)"]]
* Transparency: [intaglio (Ipe)](Home/attachment/Intaglio.pdf), [[img src=Intaglio.png alt="intaglio (png)"]], [transparency (Ipe)](Home/attachment/Transparency2.pdf), [[img src=Transparency2.png alt="transparency (png)"]]
* Tiling patterns: [tiling (Ipe)](Home/attachment/Tiling1.pdf), [[img src=Tiling1.png alt="tiling (png)"]]
* User-defined arrows: [arrows (Ipe)](Home/attachment/Arrows1.pdf), [[img src=Arrows1.png alt="arrows (png)"]]

##Figures##

* A library of figures: <http://melusine.eu.org/lab/ipe> (by Gwenaël Cléon)
<table>
	<tr>
		<th width="24%"><img src="Home/attachment/concentric_conductors.png" width=160px /></th>
		<th width="24%"><img src="Home/attachment/fullsky_2stars.png" width=160px /></th>
		<th width="24%"><img src="Home/attachment/phys102_spr2014_hihw4-3.png" width=160px /></th>
		<th width="24%"><img src="Home/attachment/prism_min_deviation.png" width=160px /></th>
	</tr>
</table>
* (Add your stuff here)

##Presentations##

<table>
	<tr>
		<th width="24%"><img src="Home/attachment/Tsp.png" width=160px /></th>
		<th width="24%"><img src="Home/attachment/Closestpair-by-divideandconquer.png" width=160px /></th>
		<th width="24%"><img src="Home/attachment/Peeling_meshed_potatoes.png" width=160px /></th>
		<th width="24%"><img src="Home/attachment/Feedlinks_in_road_networks.png" width=160px /></th>
	</tr>
	<tr>	
		<td><a href="Home/attachment/Tsp.pdf">"The Traveling Salesman Problem under squared Euclidean distances"</a><br />
			(talk given at <a href="http://stacs.loria.fr/">STACS 2010</a> by Alexander Wolff)</td>
		<td><a href="Home/attachment/Closestpair-by-divideandconquer.pdf">"Closest pair by divide and conquer"</a><br />
			(lecture by Alexander Wolff; in German)</td>
		<td><a href="Home/attachment/Peeling_meshed_potatoes.pdf">"Peeling meshed potatoes"</a><br />
			(talk by Maarten Löffler)</td>
		<td><a href="Home/attachment/Feedlinks_in_road_networks.pdf">Feedlinks for road networks"</a><br />
			(talk by Maarten Löffler; watch this with Acrobat reader in full-screen mode!)</td>
	</tr>
	<tr>
		<td><img src="Home/attachment/Mlcm-talk.png" width=160px /></td>
		<td><img src="Home/attachment/Fuzzy_flow.png" width=160px /></td>
		<td><img src="Home/attachment/Colour-patterns.png" width=160px /></td>
	</tr>
	<tr>	
		<td><a href="Home/attachment/Mlcm-talk.pdf">"An improved algorithm for the metro-line crossing minimization problem"</a><br />
			(talk given at <a href="http://facweb.cs.depaul.edu/gd2009/gd2009.asp">GD 2009</a> by Martin Nöllenburg)</td>
		<td><a href="Home/attachment/Fuzzy_flow.pdf">"Flow Computations on Imprecise Terrains"</a><br />
			(talk given at <a href="http://eurocg11.inf.ethz.ch/">EuroCG 2011</a> by Anne Driemel)</td>
		<td><a href="Home/attachment/Colour-patterns.pdf">"Colour patterns [...] of rectangular subdivisions"</a><br />
			(talk given at <a href="http://eurocg08.loria.fr/">EuroCG 2008</a> by Herman Haverkort)</td>
	</tr>
</table>
(Add your stuff here)

##Posters##

<table>
	<tr>
		<th width="48%" ><img src="Home/attachment/RAC-PSE-preview.png" width=160px /></th>
		<th width="48%" ><img src="Home/attachment/RacSim-preview.png" width=160px /></th>
	</tr>
	<tr>	
		<td><a href="Home/attachment/RAC-PSE.pdf">"Drawing Graphs with Vertices at Specified Points and Crossings at Large Angles"</a><br />
			(Poster presented at <a href="http://www.win.tue.nl/GD2011/">GD 2011</a> by Martin Fink)</td>
		<td><a href="Home/attachment/RacSim.pdf">"Simultaneous Drawing of Planar Graphs with Right-Angle Crossings and Few Bends"</a><br />
			(Poster presented at <a href="http://gd2014.informatik.uni-wuerzburg.de/">GD 2014</a> by Philipp Kindermann)</td>
	</tr>

	<tr>
		<th width="48%" ><img src="PIGRA_Poster/attachment/pigra-poster.svg" width=160px /></th>
		<th width="48%"></th>
	</tr>
	<tr>	
		<td><a href="PIGRA_Poster">"PIGRA - A Tool for Pixelated Graph Representations"</a><br />
			(Poster presented at <a href="http://gd2014.informatik.uni-wuerzburg.de/">GD 2014</a> by Benjamin Niedermann)</td>
		<td></td>
	</tr>
</table>

(Add your stuff here)

##T-shirts##

[[img src=Fuzzy_flow_Tshirt_preview.png width=160px]]<br />["Flow Computations on Imprecise Terrains"](Home/attachment/Fuzzy_flow_Tshirt.pdf) <br />(T-shirt worn at [EuroCG 2011](http://eurocg11.inf.ethz.ch) by Anne Driemel, Herman Haverkort and Rodrigo Silveira)

(Add your stuff here)

#How-tos#

##Integration with other programs##

* [Matlab figure to IPE PDF](Matlab)
* [Importing PDFs](PDFtoIPE)
* [Writing Ipe files in Java](JAVAtoIPE)

##Plotting##

* You can use [Matplotlib](http://matplotlib.org/) to create plots directly in Ipe file format, using the [Ipe matplotlib backend](https://github.com/otfried/ipe-tools/tree/master/matplotlib)
* See the plot Ipelets below.

##Creating figures##

* [Tracing over images](Tracing)
* [Adding more colours, etc](Editing stylesheets)
* [Change keyboard shortcuts](Shortcuts)
* [Change mouse behaviour](Mouse)

##Creating multi-page figures (e.g. presentations)##

* [Presentations](Presentations)

##Creating posters##

* [Posters](Posters)

##Writing Ipelets##

* Lua vs C++

#Ipelets#

The Ipe distribution already includes a few Ipelets (such as *Insert image* and *Align*) that are essential for using Ipe.  Here are other Ipelets that you may wish to install.

* [Point matching and free space diagram](http://www.inf.fu-berlin.de/inst/ag-ti/people/rote/Software/ipelets.html) (by Guenter Rote)
* [Ipelets providing access to many CGAL functions](http://www.cgal.org/Pkg/Ipelets)
* **qvoronoi** is an Ipelet to compute Voronoi diagrams, Order-2 and Order-3 Voronoi diagrams, Delaunay triangulations, and Furthest-point Voronoi diagrams. You can select marks and path objects (but only the vertices of the path are considered). The sources for this ipelet are already in the Ipe distribution (in *src/ipelets/qvoronoi*), but are not compiled by default because you need to have the [*qhull* library](http://www.qhull.org). The Windows binary distribution already contains this Ipelet.  Under Ubuntu, just install the package libqhull-dev, go into directory *src/ipelets/qvoronoi* of the Ipe distribution, call *make IPEPREFIX=/usr/local*, and copy the resulting file *build/ipelets/qvoronoi.so* as well as *src/ipelets/qvoronoi.lua* into your Ipelet directory (usually *~/.ipe/ipelets*)
* [Extract plot data](http://mail.cs.uu.nl/pipermail/ipe-discuss/2010-February/001039.html)
* [Plot functions, create parametric plots](http://www6.svsu.edu/~jhlavace/ipeplots/ipeplots.tar.bz2), the [manual](http://www6.svsu.edu/~jhlavace/ipeplots/manual.pdf) is separately available at.  An [older fork](https://github.com/zhengdao/ipelets/raw/master/plot.lua) (that uses # of samples and cubic splines) has now been incorporated into the main release.
* [Insert PDF/EPS/IPE pictures](https://github.com/zhengdao/ipelets/raw/master/epspdfipe.lua)
* [Making presentation boxes](<https://github.com/zhengdao/ipelets/raw/master/presentation.lua).  There is an [example](Home/attachment/Boxes-2.pdf).  The [Graph Ipelet](Graph_Ipelet) (see below) comes with a new version of the presentation ipelet.
* [Reload all ipelets and check for duplicate shortcuts](https://github.com/zhengdao/ipelets/raw/master/debug.lua) (good for debugging ipelet): 
* The [Graph Ipelet](Graph_Ipelet) helps when drawing graphs: you can move vertices (and edges will follow) or shorten edges (such that arrow heads touch vertex disks).
* The [GML Exporter](https://github.com/marcelrad/ipelet_gml_exporter) exports a graph to gml format. This Ipelet handles graphs similar to the [Graph Ipelet](Graph_Ipelet).
* The [Pagenumbers Ipelet](Pagenumbers_Ipelet) provides some page numbering features that are not covered by the built in page numbering mechanism of Ipe.
* The [Decorator Ipelet](Decorator_Ipelet) lets you decorate your objects.