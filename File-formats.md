## File formats

>[SVG [cairo]](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#svg-cairo)  
>[PDF to SVG](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#pdf-to-svg)  
[PNG](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#png)  
[SVG](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#svg-and-svg--dcrop)  
[SVG (dcrop)](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#svg-and-svg--dcrop)  
[EPS](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#eps)

<a id=screenshot> </a>

<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/format-dropdown-08.gif">

The *Format* dropdown box on the Config dialogue lets you choose which graphic file format OLy will use to insert musical snippets into your document.  
Each format has its specific advantages and disadvantages. 

I strongly recommend to choose the **[SVG [cairo]](#svg-cairo)** format.  
Recent OLy versions (1.1.8 or newer) already have this as their default setting as long as you don't update from a previous installation.

**Currently, OLy supports the following formats:**

**[SVG [cairo]](#svg-cairo)** (recommended)

`+` good image quality (vector format)  
`+` no dedicated templates, no additional fonts, no additional fonts required  
`+` supports inserting as separate images (system-by-system)  
requires LilyPond v. 2.23.12 (or newer) and OLy 1.1.6 (or newer)

**[PDF to SVG](#pdf-to-svg)**  

`+` good image quality (vector format)  
`+` no dedicated templates and no additional fonts required  
`-`  requires third-party conversion software  
`+` supports inserting as separate images (system-by-system)  

**[SVG [-dcrop]](#svg-and-svg--dcrop)**

`+` good image quality (vector format)  
`-` (requires dedicated templates for LY versions prior to 2.23)  
`-` requires installing additional fonts  
`-` does not support inserting as separate images (system-by-system)  
only usable in LibreOffice (not in OpenOffice)  
requires LilyPond v. 2.19 (or newer)  

**[SVG](#svg-and-svg--dcrop)**

`+` good image quality (vector format)  
`-` (requires dedicated templates for LY versions prior to 2.23)  
`-` requires installing additional fonts  
`-` no automatic cropping (must be done manually)  
`-` does not support inserting as separate images (system-by-system)  
only usable in LibreOffice (not in OpenOffice)  

**[PNG](#png)**

`-`  limited image quality (bitmap format)  
`+` works immediately, no further preparations required  
`+` usable in both LibreOffice and OpenOffice  
inserting as separate images (system-by-system) requires OLy 1.1.5 (or later) and LilyPond 2.23.5 (or later)

**[EPS](#eps)**

`+` good image quality (vector format)  
`-`  only usable in OpenOffice (not in LibreOffice)  
`+` supports inserting as separate images (system-by-system)  
`-`  images are not displayed on screen and in PDF export (only in printout).  

### **SVG [cairo]**

As of version 2.23.12, LilyPond supports the *cairo* backend which can produce svg files ready for importing into LibreOffice/Open/Office.  
You will need no special templates, no additional fonts, no additional software.  
_Therefore, this is the file format I'd currently recommend to choose._  

Activating the *Add missing "pt" unit" option can help if **SVG images** are **too small** compared to those that use a different file format.  
(For details see [https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#svg-images-are-too-small-in-comparison-to-other-image-formats](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#svg-images-are-too-small-in-comparison-to-other-image-formats) )
  
**Note to Linux users:** Maybe your Distribution still has LilyPond built without the Cairo backend.  
In this case, you can manually download the binaries you need. For details, see  
[https://www.mail-archive.com/lilypond-user@gnu.org/msg156646.html](https://www.mail-archive.com/lilypond-user@gnu.org/msg156646.html)

### **PDF to SVG**

With this option selected, OLy will call LilyPond to produce a PDF file. 
Unlike with the SVG option, this works with any template, no restrictions apply. 
Also, no additional fonts have to be installed.  

However, as a second step, this PDF file has to be converted into an SVG file which then will be inserted into your LO document. 
That means, you will have to install an additional conversion software.  
In OLy's Config dialogue, you need to specify the exact command line to be called. 

* **For Linux and Mac**, this is easy: You can install the "pdf2svg" package via your package manager.  
  In the terminal, you should be able to install it with  
  `sudo apt-get install pdf2svg`  
  
  The default settings for the command line to be called should already be visible in the Config dialogue:  

  <img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/pdf2svg-linux-01.png">  
  
  As command in the first edit field you simply need `pdf2svg`. The checkbox for `"*.svg*"` needs to be activated. Leave the second edit field empty.  
  
  That's all. The resulting command line will look similar to this (replace "klaus" with your actual user name):  
  `pdf2svg "/home/klaus/.cache/OOoLilyPond/tmp/OOoLilyPond.pdf" "/home/klaus/.cache/OOoLilyPond/tmp/OOoLilyPond.svg"`  
  
  Between the contents of the two edit fields, OLy inserts the filename `OOoLilyPond.pdf` preceeded by the correct path, wrapped in quotation marks - and (if the checkbox is activated) the same with `OOoLilyPond.svg`.

* **For Windows**, a suitable third-party tool has to be installed at your own risk.  
At the moment, you have the choice between two options:

  *  1.) **[PdfToCairo](http://blog.alivate.com.au/poppler-windows/)** is a lightweight solution, free but not open source. File conversion works pretty fast.  
It can be found <a id=footnote1source>here</a>[\*<sup>1</sup>](#footnote1):  
      
      Direct download: http://blog.alivate.com.au/wp-content/uploads/2018/10/poppler-0.68.0_x86.7z  
      There is no installation, you just unpack its contents to a location of your choice (for example `C:\Portable\`).  
    
      Back to the Config dialogue: 
      In the first edit field, specify the complete path to the executable file, wrapped in quotation marks, add a whitespace and the parameter `-svg` (for example  
      `"C:\Portable\poppler-0.68.0\bin\pdftocairo.exe" -svg`.  
      The checkbox should not be activated, the second edit field must be empty.  
  
      <img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/pdf2svg-windows-02.gif">  
  
      As above, OLy inserts the PDF file name including its path.  
      In my case ("Klaus" is my user name) the resulting command line is:  
      `"C:\Portable\poppler-0.68.0\bin\pdftocairo.exe" -svg "C:\Users\Klaus\AppData\Local\Temp\OOoLilyPond.pdf"`

  *  2.) **[Inkscape](https://inkscape.org/)** is a rather big download and conversion takes more time than with PdfToCairo, but it's well-known and open source.  
      Maybe you already have it on your PC. If not, you can download it here:  
      https://inkscape.org/release/1.1/platforms/  
      You'll need Inkscape V. 1.1 (or later) and OLy V. 1.1.2 (or later).
    
      In the [Config dialog](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#paths-executables-etc), go to the "External PDF to SVG conversion command" text field and insert  
    `"C:\Program Files\Inkscape\bin\inkscape.exe" --export-type="svg" --pdf-poppler`  
      (The path to `inkscape.exe` might need to be adapted if you haven't installed it at the default location.)  
      The checkbox and the small text field at the right should both be empty.  
  
      <img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/pdf2svg-windows-03.gif">  
  

That's it. 

### **SVG** and **SVG [-dcrop]**  
This format is more or less deprecated. As of LilyPond 2.23.12, it's better to use the [SVG [cairo]](#svg-cairo) format.

There are two different ways to use the SVG file format. It is only supported by LibreOffice (and not by OpenOffice. The latter cannot import SVG files produced by LilyPond when using the "SVG" or "SVG [-dcrop]" format). 

* probably you have to install some fonts, for detailed instructions see [SVG formats: Providing fonts](https://github.com/OOoLilyPond/OOoLilyPond/wiki/SVG-formats-Providing-fonts#svg-formats-providing-fonts)
* For older LilyPond versions, SVG format requires templates marked [SVG] in their name, SVG [-dcrop] format requires templates marked [SVG -dcrop].  
As of LilyPond 2.23.12 (maybe even earlier), this is no more necessary. For details see [https://www.mail-archive.com/lilypond-user@gnu.org/msg151289.html](https://www.mail-archive.com/lilypond-user@gnu.org/msg151289.html)

The "**SVG [-dcrop]**" format might be the recommended option for you if you don't want to install additional conversion software (which would be necessary for using "PDF to SVG", see below.)  
Attention, this requires LilyPond V. 2.19 or newer. Older LilyPond versions up to 2.18 didn't yet know the `-dcrop` parameter.

The "**SVG**" format is the only one that has no automatic cropping, so it requires you to do that manually. See [SVG: Manual cropping](https://github.com/OOoLilyPond/OOoLilyPond/wiki/SVG-Manual-cropping#svg-manual-cropping).

"[SVG]" templates that date from an OLy version starting with 0.5 need some additional modification. If you haven't already done that in the past, here is a step-by-step guide: [SVG - Adapting older templates](https://github.com/OOoLilyPond/OOoLilyPond/wiki/SVG-Adapting-older-templates#svg-adapting-older-templates).

### **PNG**

Up to OLy 1.1.6, this file format was used by default, because it works equally in LibreOffice and OpenOffice, on Windows, Linux or Mac. 
No additional steps have to be taken before using it. 

The **Resolution** for PNG images can be specified. The default value (300) should be usable. Increasing this value will raise image quality, but also the file size.

However, PNG is not the best choice with regard to image quality: [File formats - bitmap vs. vector](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats-bitmap-vs.-vector#file-formats-bitmap-vs-vector).

To use PNG with the *"insert as separate images (system-by-system)"* option, you'll need OOoLilyPond 1.1.5 (or later) and LilyPond 2.23.5 (or later).

### **EPS**
EPS is a vector format. However, there are several reasons why I would not recommend it for daily use:

At the moment, EPS is only usable in OpenOffice. LibreOffice cannot handle it. 

EPS images are printed correctly, but OpenOffice does not display them on screen. It's helpful to use PNG format at first. Once the musical snippets look as indended, they can be recompiled using the EPS format.

EPS images also are missing in PDF export.  
At least on Windows, there is a workaround for that: Printing the document with a "print to pdf" driver leads to correct results. Those printer drivers create a PDF file instead of printing on paper. 
Windows 10 has a built-in printer driver named _"Microsoft Print to PDF"_ that works well here. 

------

<a id="footnote1">\*<sup>1)</sup></a>
While I don't know if I should recommend a software I barely know, all I can say is, I've been using it for several years now (since November 2019) and to me it performs allright. 

Apparently it consists of the same two libraries (*poppler* and *cairo*) as pdf2svg, ported to windows. 

There is no license information for this software, but as the [poppler](https://poppler.freedesktop.org/) library is licensed under [GPL v2 or v3](https://gitlab.freedesktop.org/poppler/poppler/-/blob/master/README.md#poppler-a-pdf-rendering-library), the same ought to apply as well for any software that is using it.

In other words: There should be no restrictions to download and use it for OLy.

If you know any other tools for that conversion task, I'd be happy to mention them here. 
[<sup>(back)</sup>](#footnote1source)

------