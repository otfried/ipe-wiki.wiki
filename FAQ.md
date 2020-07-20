Frequently asked questions
==========================

Where can I get support for Ipe?
--------------------------------------------------------

You are already looking at the __FAQ__ - good!

Have you looked at the [manual](http://ipe.otfried.org/manual/manual.html)? 

Your next stop for support is this __Wiki__ - you are in the right place!

If you need help compiling or using Ipe, please post on the [Ipe
discussion list](http://lists.science.uu.nl/mailman/listinfo/ipe-discuss).

If you have found a bug in Ipe, please go to [Ipe-issues](https://github.com/otfried/ipe-issues/issues).  Verify that the bug
has not been reported before, and file a bug report. (If the bug has
been reported before but is not fixed yet, you can add additional
information to the existing bug report that would help solve the
problem.)

If you want to say how much you love Ipe, you can like Ipe or comment
on its [Facebook page](https://www.facebook.com/drawing.editor.Ipe7)
or even send email to the author.  But please note that he hardly ever
replies directly to Email about Ipe (he has a day job and many
demanding students to advise).


Online Latex-compilation does not work
--------------------------------------

If you get authentication errors for the online Latex compilation service, try using the HTTP protocol instead of HTTPS.
You would need change the preference
```
prefs.latex_service_url = "http://latexonline.cc"
```
(So change `https` to `http`.)

You will need to disable and again enable online compilation from the Help menu for the change to take effect.)


Ipe doesn't work correctly on Ubuntu
------------------------------------

Several users reported problems with Ipe when compiled with Qt5 and running on Ubuntu, in particular when not using the Unity environment (but GNOME etc.).

One symptom is that some keyboard shortcuts do not work.   Another symptom is that the menu bar does not appear.

This is a known bug in the `appmenu-qt5` component in Ubuntu.  There is a workaround:  set the environment variable `QT_QPA_PLATFORMTHEME` to the empty string before starting Ipe. (See http://askubuntu.com/questions/742127/ctrl-shortcuts-not-working-in-vlc.)

Another solution is to compile with Qt4, see https://github.com/otfried/ipe-wiki/wiki/Downloading,%20Compiling,%20and%20Installing%20Ipe#debian-ubuntu-mint-with-qt-4.

A more drastic solution is to simply remove the package `appmenu-qt5`, like this:

```
sudo apt-get remove appmenu-qt5
```

For more information, see https://github.com/otfried/ipe-issues/issues/42, https://github.com/otfried/ipe-issues/issues/29, and https://bugs.launchpad.net/ubuntu/+source/appmenu-qt5/+bug/1307619.


How do I run Ipe on a HiDPI display?
--------------------------------------------------------

Ipe currently doesn't adapt to high-resolution displays automatically on Windows and Unix.  To run Ipe on such a display, set the preferences `prefs.ui_scale` and `prefs.toolbar_scale` (see *Customizing Ipe* in the [manual](http://ipe.otfried.org/manual/manual.html)).


I want more/other choices for colors!
--------------------------------------------------------

The colors available in the drop-down box are taken from your
document's stylesheets (like any other symbolic attribute - see the
section on symbolic attributes in the
[manual](http://ipe.otfried.org/manual/manual.html)).
  
To have more colors available, you can either add a new stylesheet, or
modify the basic stylesheet added to new documents by Ipe. See the
manual section on __Stylesheets__.

Attributes do not update
--------------------------------------------------------

When you click on a line, the line attributes (thickness, arrow head
etc.) don't update in the __Properties__ - they remain as they were
set.

In Microsoft software like Word the user interface automatically picks up the
settings from the current spot in the document. I don't like this
behavior, and Ipe won't adopt this.  It would cause users to
inadvertently reuse the properties of objects they had previously
selected, instead of the standard settings they started with (and
wanted).

Note that this is not a problem in, say, Microsoft Word: When you
click somewhere to start typing text, the toolbar will revert to the
settings active at this spot of the document.  This 'reverting'
wouldn't be possible in Ipe.

You can, however, copy object properties from an object to the user interface and from there to other objects with the operations *Pick properties* and *Apply properties*.


How do I use Ipe figures in beamer?
--------------------------------------------------------

If you make an animated figure in Ipe (that is, an Ipe page with
several views), you can use it in beamer like this: 

    \includegraphics<1>[page=1]{ipefig}
    \includegraphics<2>[page=2]{ipefig}

You may also like [Suresh's
tip](http://geomblog.blogspot.com/2009/09/beamer-ipe-views.html) on
this topic. 


When Ipe refuses to open a PDF file you created with Ipe
--------------------------------------------------------

This usually happens because you have been previewing the PDF 
document, and the previewer took the liberty to overwrite the original file.

Ipe PDF files contain Ipe markup hidden inside the PDF structure.  When 
the file is modified by any other tool, this markup is lost, and Ipe 
will no longer be able to read it. 

So please be careful with PDF viewers that have the capability to 
overwrite the file being viewed, in particular the Preview.app 
on recent version of Mac OS X.

Fortunately, the OSX Preview.app has inbuilt versioning. So from within Preview.app, try:
"File -> Revert To -> Browse All Versions ...", select the earliest available version, hit "Restore" and close the document. And voila, Ipe should be able to
open the file again.