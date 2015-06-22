#Downloading Ipe#

Binary Ipe packages are available for a number of platforms:

##Windows##

A Windows package for Ipe is on [GitHub](https://github.com/otfried/ipe/tree/master/releases).

##Mac OSX##

A Mac OSX package for Ipe is on [GitHub](https://github.com/otfried/ipe/tree/master/releases).

##Debian and Ubuntu##

Ipe is included in Debian and Ubuntu and can be installed by saying
**apt-get install ipe**.  (You may need to say **apt-get update** first to
make sure you get the latest version.)
  
The [Debian package for Ipe](http://packages.debian.org/src:ipe) is
maintained by Steve Robbins.  The Ubuntu package is created from the
Debian package by a Ubuntu packaging team.

##openSuse##

RPM packages for openSuse are available through the [openSUSE build
service](http://software.opensuse.org/search).
  
This package is maintained by Radomir Cernoch.

#Compiling and Installing Ipe#

##Linux##

###Ubuntu###

Download and uncompress the file with the source code (I will assume
it is in the folder ipe). Then, type the following commands.  (Change
7.x.y to the current Ipe version, e.g. 7.1.8.)

    $ sudo apt-get install checkinstall zlib1g-dev libqt4-dev
    $ sudo apt-get install libfreetype6-dev libcairo2-dev libjpeg8-dev
    $ sudo apt-get install liblua5.2-dev gsfonts
    $ cd ./src
    $ make IPEPREFIX=/usr/local IPE_USE_ICONV=-DIPE_USE_ICONV
    $ sudo checkinstall --pkgname=ipe --pkgversion=7.x.y --backup=no \
    	 --fstrans=no --default make install IPEPREFIX=/usr/local
    $ sudo cp ../fontmaps/gsfonts-fontmap.xml \
      	    /usr/local/share/ipe/7.x.y/fontmap.xml
    $ sudo ldconfig

Finally, you might add a menu item pointing to /usr/local/bin/ipe.

###Fedora###

Download and uncompress the file with the source code (I will assume
it is in the folder ipe). Then, type the following commands. Commands
started with # should be typed as root.

    # yum -y install cairo-devel qt-devel lua-devel gcc gcc-c++
    $ cd ipe/src
    $ make IPEPREFIX=/usr/local
    # make install IPEPREFIX=/usr/local
    # echo /usr/local/lib/ >/etc/ld.so.conf.d/ipe7.conf
    # ldconfig
    $ ipe

###Archlinux###

If you have yaourt installed:

    yaourt -S ipe --noconfirm

In the future, when ipe is in community repository, then it would be
possible to always do

    pacman -S ipe

(This is not possible yet. So please vote for it to happen at
http://aur.archlinux.org/packages.php?ID=7971)

##Mac OSX##

See the instructions in the *install.txt* file in the source distribution 

.. or, using MacPorts, just do

    sudo port install ipe

(you may need to clean up files from a previous non-macports
installation first)
