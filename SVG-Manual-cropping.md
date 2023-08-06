# SVG: Manual cropping

| Advice: |
| :--- |
|    |
| This page is obsolete. The information here might only be interesting for you if you really need to use the "svg" format, which is no more necessary. As of OLy 1.1.6, it is recommended to use the new "**[svg [cairo]](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#screenshot)**" format which will make your life easier. |
|    |


Standard templates in OLy make use of <code>include "lilypond-book-preamble.ly"</code>. This will <em>not</em> work with the <code>.svg</code> backend. Therefore, for every template there is a "[SVG]" version that works without <code>lilypond-book-preamble</code>. 

That means, however, there's no automatic **cropping** (removing empty whitespace around the musical snippet).
Those templates use the <em>Line Width</em> field for "paper" width, and a "paper" height must be specified as well:

<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/image-height-02.gif">

After compiling, the resulting image will have <em>exactly</em> the intended dimensions:

<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/OLy02-Uncropped-Snippet-01.gif">

To get rid of the unnecessary white margins, one could adjust the width and height values by trial-and-error and recompile several times. But I think it's much easier to manually crop the image by selecting it and hitting the appropriate button (or right-clicking it and choosing the "Crop" command from the context menu):

<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/OLy02-Cropping-01b.gif">

The green dots turn into red cropping marks that can be dragged to a new position:

<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/OLy02-Cropping-02.gif">

When editing an existing OLy object, you won't always have to repeat the cropping procedure. In the main OLy window, you can choose to keep the object's current size and crop settings:


<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/keep-size-02.gif">

In the <em>Config</em> dialog, you can specify if you want this option to be turned on or off by default. There are independent settings for Writer, Calc, Impress and Draw.