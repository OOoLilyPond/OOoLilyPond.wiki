# Installation

The most recent OLy version can always be found at the top of the <a href="https://github.com/OOoLilyPond/OOoLilyPond/wiki/Downloads#downloads">Download</a> page. (You can also look at the [Releases](https://github.com/OOoLilyPond/OOoLilyPond/releases) page.)  
The file you need to download has a name like `OOoLilyPond-1.X.X.oxt`.

In LibreOffice, 

* open the extension manager (Tools -&gt; Extension Manager),
* click the "Add" button which will open a file dialog,
* select the <code>*.oxt</code> file you've just downloaded,
* confirm with the "Open" button.

* When asked for whom you want to install the extension, you can choose "only for me" which won't require administrator privileges on your system. 
* After successful installing, close the extension manager.
* Probably you will now be requested to restart LibreOffice.

After restarting, LibreOffice will have a new "OLy" toolbar in Writer, Calc, Impress and Draw. It contains an "OLy" button that launches the extension.  
(The "Batch" button is discussed in a later chapter: [Advanced features - Batch processing](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Advanced-features#batch-processing))

![OLy button](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/oly-button-01.png)

* By the way: Please make sure that you have [LilyPond](http://www.lilypond.org/) installed on your Computer. ;-)

Congratulations - you are now ready for the next chapter: [Tutorial](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Tutorial#tutorial).  
There you will find a last adjustment to do in the configuration dialog.

## Recommended additional software

With some additional software from the net, you can further increase the possibilities that OLy offers you.  
Here is a recommendation that you should not miss: 

### Frescobaldi as external editor

OLy's built-in text editor only has very limitied capabilities.  
Working gets much more comfortable by [using an external editor](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Advanced-features#using-an-external-editor). 

* **Frescobaldi** is a taylor-made editor for working with LilyPond files: 
https://frescobaldi.org/  (Download: https://frescobaldi.org/download)
  
  
------
  
  
| Advice:  |  
| :----- |
| The following recommendation "PDF to SVG conversion" is no more necessary if you have recent versions of **LilyPond** (**2.23.12** or newer) and **OLy** (**1.1.6** or newer). You can then use the new default "**[svg [cairo]](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#screenshot)**" format and won't need any conversion software. |


### (PDF to SVG conversion)
For better image quality, you can use the [*PDF to SVG* file format](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#pdf-to-svg). The description there explains what to do and where to find the software. 

In short: 

* Linux/Mac: Install `pdf2svg` via your package manager
* Windows: http://blog.alivate.com.au/poppler-windows/ or [Inkscape](https://inkscape.org/release/1.1/platforms/)

