Frequently asked questions
==========================

Where can I get support for Ipe?
--------------------------------------------------------

You are already looking at the __FAQ__ - good!

Have you looked at the [manual](http://ipe.otfried.org/manual/manual.html)? 

Your next stop for support is this __Wiki__ - you are in the right place!

If you need help compiling or using Ipe, please post on the __Ipe discussion list__.

If you have found a bug in Ipe, please go to [Ipe bugzilla](http://ipe.otfried.org/bugzilla.html).
Verify that the bug has not been reported before, and file a bug report. (If the bug has been reported before but is not fixed yet, you can add additional information to the existing bug report that would help solve the problem.)

If you want to say how much you love Ipe, you can like Ipe or comment on its [Facebook page](https://www.facebook.com/drawing.editor.Ipe7) or even send email to the author. 
But please note that he hardly ever replies directly to Email about Ipe (he has a day job and many demanding students to advise).

I want more/other choices for colors!
--------------------------------------------------------

The colors available in the drop-down box are taken from your
document's stylesheets (like any other symbolic attribute - see the
section on symbolic attributes in the manual).
  
To have more colors  available, you can either add a new stylesheet, or modify the basic stylesheet added to new documents by Ipe. See
the manual section on __Stylesheets__.

Attributes do not update
--------------------------------------------------------

When you click on a line, the line attributes (thickness, arrow head etc.) don't update in the __Properties__ -  they remain as they were set.

I know that Microsoft software has his behavior, but I don't like
it, and Ipe won't adopt this.  It would cause users to inadvertently
reuse the properties of objects they had previously selected,
instead of the standard settings they started with (and wanted).

Note that this is not a problem in, say, Microsoft word: When you
click somewhere to start typing text, the toolbar will revert to the
settings active at this spot of the document.  This 'reverting'
wouldn't be possible in Ipe.

How do I use Ipe figures in beamer?
--------------------------------------------------------

If you make an animated figure in Ipe (that is, an Ipe page with several views), you can use it in beamer like this:

    \includegraphics<1>[page=1]{ipefig}
    \includegraphics<2>[page=2]{ipefig}

You may also like [Suresh's tip](http://geomblog.blogspot.com/2009/09/beamer-ipe-views.html) on this topic.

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
