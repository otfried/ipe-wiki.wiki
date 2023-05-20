Frequently asked questions
==========================

Most of the **FAQ** has moved to the [manual](https://otfried.github.io/ipe/).

Here remain only a few old questions that are already somewhat outdated.
 

Ipe doesn't work correctly on Ubuntu
------------------------------------

Several users reported problems with Ipe when compiled with Qt5 and running on Ubuntu, in particular when not using the Unity environment (but GNOME etc.).

One symptom is that some keyboard shortcuts do not work.   Another symptom is that the menu bar does not appear.

This is a known bug in the `appmenu-qt5` component in Ubuntu.  There is a workaround:  set the environment variable `QT_QPA_PLATFORMTHEME` to the empty string before starting Ipe. (See http://askubuntu.com/questions/742127/ctrl-shortcuts-not-working-in-vlc.)

A more drastic solution is to simply remove the package `appmenu-qt5`, like this:

```
sudo apt-get remove appmenu-qt5
```

For more information, see https://github.com/otfried/ipe-issues/issues/42, https://github.com/otfried/ipe-issues/issues/29, and https://bugs.launchpad.net/ubuntu/+source/appmenu-qt5/+bug/1307619.


How do I run Ipe on a HiDPI display?
--------------------------------------------------------

Ipe currently doesn't adapt to high-resolution displays automatically on Unix.  To run Ipe on such a display, set the preferences `prefs.ui_scaling` and `prefs.toolbar_scaling` (see *Customizing Ipe* in the [manual](https://otfried.github.io/ipe/)).


