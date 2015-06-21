#Downloading Ipe#

Binary Ipe packages are available for a number of platforms:

##Windows##

A Windows package for Ipe is on [GitHub](https://github.com/otfried/ipe/tree/master/releases)

##Mac OSX##

A Mac OSX package for Ipe is on [GitHub](https://github.com/otfried/ipe/tree/master/releases)

##Debian and Ubuntu##

Ipe is included in Debian and Ubuntu and can be installed by saying
*apt-get install ipe*.  (You may need to say *apt-get update* first to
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

On Ubuntu, do the following:

    # Download and untar the source package.
    # Edit ./src/config.mak, uncomment the line #IPEPREFIX  := /usr/local
    # Install the following:
      sudo apt-get install liblua5.2-dev libqt4-dev libcairo2-dev checkinstall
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
    $ make IPEPREFIX=/usr/local
    # make install IPEPREFIX=/usr/local
    # echo /usr/local/lib/ >/etc/ld.so.conf.d/ipe7.conf
    # ldconfig
    $ ipe

On Archlinux, do the following (if you have yaourt installed):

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

(you may need to clean up files from a previous non-macports installation first)