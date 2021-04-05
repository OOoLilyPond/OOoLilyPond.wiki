# Troubleshooting
Here are some known problems and their solutions.

>[Starting OOoLilyPond fails with an error message](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#starting-ooolilypond-fails-with-an-error-message)  
[OOoLilyPond objects created in Writer are not recognized in Draw or Impress](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#ooolilypond-objects-created-in-writer-are-not-recognized-in-draw-or-impress)  
[Execution aborts with error message "Incorrect property value"](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#execution-aborts-with-error-message-incorrect-property-value)

If OOoLilyPond gives you any further headache, you can [open an issue](https://github.com/OOoLilyPond/OOoLilyPond/issues) here on GitHub, or you can write to  

<a id="envelope">![a](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-a.png)</a>![b](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-b.png)![c](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-c.png)![d](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-d.png)![e](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-e.png)![f](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/score-f.png)


---

### Starting OOoLilyPond fails with an error message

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

### OOoLilyPond objects created in Writer are not recognized in Draw or Impress

**If you copy-paste an OOoLilyPond object from a Writer document to a Draw/Impress document, the object is no more recognized as OOoLilyPond object (*"The selected object is not an OLy object"*) and can no more be edited.**


When using the "Direct" [insert method](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#insert-images), 
Writer uses a unique graphics type that Draw and Impress don't understand. Using the "Via clipboard" insert method will make the object readable by Draw and Impress: 

1. In the [Config dialogue](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#configuration-dialogue), set the [insert method](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#insert-images) for Writer to "Via clipboard"
2. Re-compile the OLy object
3. Copy the object into the clipboard
4. Paste it into a Draw or Impress document. This copy can be edited in Draw/Impress.  

Now you can set the [insert method](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#insert-images) for Writer back to "Direct".

---

### Execution aborts with error message "Incorrect property value"

This happens due to a [bug in LibreOffice 6.1.0 to 6.1.4](http://document-foundation-mail-archive.969070.n3.nabble.com/API-CHANGE-dropping-string-properties-which-use-vnd-sun-star-GraphicObject-URL-tp4235349p4247610.html).  
In newer versions, the problem should be gone.

The affected Versions are  
* Writer: 6.1.0 and 6.1.1
* Draw and Impress: 6.1.0, 6,1,1, 6.1.2, 6.1.3 and 6.1.4

---