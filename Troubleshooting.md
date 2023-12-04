# Troubleshooting
Here are some known problems and their solutions.

>* [SVG images are **too small** in comparison to other image formats](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#svg-images-are-too-small-in-comparison-to-other-image-formats)  
>* [No cropping, instead I get a **whole-page image** with **large unused borders**](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#no-cropping-instead-i-get-a-whole-page-image-with-large-unused-borders)
 

Error messages: 
>* [*"**BASIC runtime error. An exception occurred...**"* when starting OOoLilyPond](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#basic-runtime-error-an-exception-occurred-when-starting-ooolilypond)  
>* [*"**fatal error: compiled without CAIRO_BACKEND**"* when clicking LilyPond button](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#fatal-error-compiled-without-cairo_backend-when-clicking-lilypond-button)
>* [*"**Incorrect property value**"*, execution aborts](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#incorrect-property-value-execution-aborts)  
>* [*"**Please correct the language file or choose another one**"*](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#please-correct-the-language-file-or-choose-another-one)
>* [*"**The selected object is not an OLy object**"*](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#the-selected-object-is-not-an-oly-object)
>* [*"**There is no EPS/PNG/SVG output**"*, execution aborts](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#there-is-no-epspngsvg-output-execution-aborts)

If OOoLilyPond gives you any further headache, you can [open an issue](https://github.com/OOoLilyPond/OOoLilyPond/issues) here on GitHub, or you can write to  

<a id="envelope">![a](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-a.png)</a>![b](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-b.png)![c](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-c.png)![d](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-d.png)![e](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-e.png)![f](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-f.png)
  

---

### SVG images are too small in comparison to other image formats
  
In certain cases it can happen that the images produced by LilyPond are too small compared to those that use a different file format:

![format-dropdown-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/issue-10-01.gif)
  
To be precise, this might happen if the images are created using the *Cairo* library...   
The problem is described in detail here:  
[https://github.com/OOoLilyPond/OOoLilyPond/issues/10](https://github.com/OOoLilyPond/OOoLilyPond/issues/10)  
The problem is caused by a missing "pt" unit inside the SVG file in its *width* and *height* statement.  

At the moment (December 2023) it has only been observed on Linux systems, but in the future, Windows and Mac users might be affected as well.  
  
**Solution:** OLy offers an option to check SVG files for the presence of a "pt" unit and add it, if necessary.  
It can be activated in the [Config dialogue](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#configuration-dialogue):  

![config-pt-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-pt-01.gif)  

---

### No cropping, instead I get a whole-page image with large unused borders

If you use the PNG, EPS or "PDF to SVG" file format, your template should contain  
`\include "lilypond-book-preamble.ly"` (see "[Understanding Templates](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Understanding-templates#preamble)")  

Attention: LilyPond versions 2.23.5 and later [require OLy 1.1.5](https://github.com/OOoLilyPond/OOoLilyPond/wiki/News#using-lilyponds-current-development-versions) (or later).  
  
---

### *"BASIC runtime error. An exception occurred"...* when starting OOoLilyPond  

**Starting OOoLilyPond fails with an error message:**  

> **BASIC runtime error.  
> An exception occurred   
> Type: com.sun.star.container.NoSuchElementException  
> Message: .**

If this happens, probably the user profile of LibreOffice/OpenOffice is corrupted by a bug in either Office itself or an extension.  
The solution is to reset the user profile:

1. Uninstall OOoLilyPond via the Extension Manager.  
2. Rename the LO profile folder as desribed here:
https://wiki.documentfoundation.org/UserProfile#Resolving_corruption 
(under "**LibreOffice 5.2 and older**"!)  
Eventually it's not necessary to delete/rename the whole profile folder. Deleting/renaming the subfolder "extensions" inside the profile folder can do the trick.  
Other customizations in your LO installation might remain untouched by that. But it will affect every LO extension you have installed, so be prepared that you have to re-install them.  
3. Reinstall OOoLilyPond  
   
---

### *"fatal error: compiled without CAIRO_BACKEND"* when clicking LilyPond button

This can happen to Linux users. Maybe your Distribution still has LilyPond built without the Cairo backend.  
In this case, you can manually download the binaries you need. For details, see  
[https://www.mail-archive.com/lilypond-user@gnu.org/msg156646.html](https://www.mail-archive.com/lilypond-user@gnu.org/msg156646.html)  
  
---

### *"Incorrect property value"*, execution aborts

This happens due to a [bug in LibreOffice 6.1.0 to 6.1.4](http://document-foundation-mail-archive.969070.n3.nabble.com/API-CHANGE-dropping-string-properties-which-use-vnd-sun-star-GraphicObject-URL-tp4235349p4247610.html).  
In newer versions, the problem should be gone.

The affected Versions are  
* Writer: 6.1.0 and 6.1.1
* Draw and Impress: 6.1.0, 6,1,1, 6.1.2, 6.1.3 and 6.1.4

---

### *"Please correct the language file or choose another one"*...  

Your language files contain entries that OLy does not understand, e.g.:

![language-error-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/language-error-01.gif)  
  
This can happen if you go back to a privious version of OLy.  
Probably your language files contain translations for new features that your older version does not know.  
  
**Solution:** Open the [Config dialogue](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#configuration-dialogue), there click the ["Restore language files"](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#restore-language-files) button.  
This should fix the problem.

---

### *"The selected object is not an OLy object"*  

**OOoLilyPond objects created in Writer are not recognized in Draw or Impress**

**If you copy-paste an OOoLilyPond object from a Writer document to a Draw/Impress document, the object is no more recognized as OOoLilyPond object (*"The selected object is not an OLy object"*) and can no more be edited.**


When using the "Direct" [insert method](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#insert-images), 
Writer uses a unique graphics type that Draw and Impress don't understand. Using the "Via clipboard" insert method will make the object readable by Draw and Impress: 

1. In the [Config dialogue](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#configuration-dialogue), set the [insert method](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#insert-images) for Writer to "Via clipboard"
2. Re-compile the OLy object
3. Copy the object into the clipboard
4. Paste it into a Draw or Impress document. This copy can be edited in Draw/Impress.  

Now you can set the [insert method](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#insert-images) for Writer back to "Direct".

---

### *"There is no EPS/PNG/SVG output"*, execution aborts

For further information about what has occured, you can read LilyPond's compiler messages by clicking the "Ly Output" button. 

* Do you have severe errors in your LilyPond code that prevented successful compiling?
You can also jump to the reported errors with the "arrow" buttons at the bottom left of the editor window.

* Did you try to produce SVG output, and your template uses "lilypond-book-preamble.ly" (see above)? The preamble prevents the creation of a SVG file.

* In SVG mode, if your "paper" size for the music snippet is too small, LilyPond will split up its output into multiple images named "OOoLilyPond-page-1.svg", "OOoLilyPond-page-2.svg" etc. Those are not recognized, hence the error message. 

You can also specify "page-count = 1" to prevent the creation of multiple images. But if your paper size is to small, there's no image at all. 
Check Ly output for messages like "**tried to space systems on a bad number of pages**" or "**number of pages is out of bounds**".

---

