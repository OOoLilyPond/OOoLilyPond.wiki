# Configuration dialogue

This dialogue window offers the settings to customize OLy to your needs.

>[Default values for Writer / Calc / Impress / Draw](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#default-values-for-writer--calc--impress--draw)  
[Appearance](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#appearance)  
[Paths, executables etc.](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#paths-executables-etc)  
[Formats](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#format)  
[Buttons](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#buttons)

The config dialogue can be opened from the main window by clicking the "Config" button...   

![Editor two-buttons](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/editor-two-buttons-04.png)

...and looks like this: 

![config-default-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-default-07.png)   
  
### Cancel / Abort

OLy's Config dialogue does not have a "Cancel" or "Abort" button.  
In case you want to close the window without saving your settings, you can click the standard window control "x" at the top right corner - or simply hit the `Esc` button on your keyboard.

![config-closing](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-closing-01.png)

## Default values for Writer / Calc / Impress / Draw

Here you can set the default values for OLy.  
There are independent settings for Writer, Calc, Impress and for Draw.  
Click on the Tab-like buttons to select for which document type you want to change your defaults.

![config-default-values-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-default-values-04.png)

### Template
Choose the template that will be pre-selected when creating a new OLy object. 

* ### Line width
* ### Staff size
Here you can specify default values to be applied for every new OLy object.  
If the **"From Template"** box is checked, OLy will instead use the values that are found in the selected template.

### "Anchor" and "Wrap" settings
Choose which options will be pre-selected in the OLy editor window. "Anchor" settings exist in Writer and Calc documents, "Wrap" settings only in Writer documents. 

### Insert images
OLy knows two different methods to insert images into your document. By default, the "direct" method is used. 
Usually there should be no need to change this setting. It should work well in LibreOffice and current versions of OpenOffice. 

Only if you have an old version of OpenOffice (prior to 3.4.1) it might be necessary to choose the "via clipboard" method. (Maybe it's even better to update OpenOffice?) 

### Keep size & crop settings

Choose if [this option in the OLy editor](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Editor-%28main-window-reference%29#keep-size--crop-settings) will be turned on or off by default.


## Appearance

![config-appearance-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-appearance-01.png)

### Language file

The language of the user interface can be changed by selecting a language file in the <em>Config</em> dialog.

At the moment, English, French, German and Spanish are available.  
OLy will offer you all files that it can find in the [language file path](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#language-file-path) (its location can be found below in the <em>Config</em> dialog). Those language files contain all the strings that OLy needs for dialogs and messages.

In case you think that your native language is missing here, and you feel like contributing some work, you can translate one of [those files](https://github.com/OOoLilyPond/OOoLilyPond/tree/master/extension/Language) into your language. They contain some helpful comments (that don't need to be translated), so you will easily find your way.  
If you are interested in doing such a work, you can [contact me](https://github.com/OOoLilyPond/OOoLilyPond/wiki#envelope) or open an [issue](https://github.com/OOoLilyPond/OOoLilyPond/issues) here on GitHub.

### Editor font name & size

Here you can specify what font will be used in the editor pane of OLy's main window.  
Unfortunately, LibreOffice does not offer a dialogue to comfortably choose fonts. However, you can use the dropdown box in LibreOffice Writer to choose a font and copy-paste its name here. 

## Paths, executables etc.

![config-paths-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-paths-04.png)

### Include statement(s)

Despite being designed for "small" snippets that don't exceed one page, OLy can be used for demanding tasks.

Using <a href="http://lilypond.org/doc/v2.19/Documentation/notation/including-lilypond-files.de.html">include files</a> helps keeping your main LilyPond file clear and comprehensible. If you have definitions for functions or variables that you use in multiple LilyPond documents, it's always a good option to have them in a separate include file. For example, <em><a href="https://openlilylib.space/">openLilyLib</a></em> entirely relies on include files.

When including a file that is <em>not</em> located in the same folder as the main <code>.ly</code> file (or in one of LilyPond's default folders), its path must be specified. Apart from providing the absolute path in every include statement, there is a more elegant solution: LilyPond allows to specify a list of folders where it looks for include files. IDEs like Frescobaldi make use of that option.

In the OLy Config dialog, you can specify a string containing one or more of such paths.  
That string may contain one or multiple include statements as described in the <a href="http://lilypond.org/doc/v2.18/Documentation/usage/command_002dline-usage#basic-command-line-options-for-lilypond">LilyPond usage manual</a>:  
 <code>-I"<em>path</em>"</code>  
(In short: *minus* sign, *capital* letter *i*, quotation mark, *path*, quotation mark)

For example, if I need to specify two paths  
<code>C:\Users\Klaus\Documents\MyScores</code> and <code>D:\MyLibrary</code>,  
the resulting string reads:  
<code>-I"C:/Users/Klaus/Documents/MyScores/" -I"D:/MyLibrary/"</code>  
(Note that LilyPond expects the paths to be written with forward slashes, even in Windows. Don't worry, if you use backward slashes, OLy will replace them for you.)

In addition, OLy will first look for include files in the folder where your LibreOffice document is located. This makes it easier to work with documents you have received from other users. No need to place their include files inside your own include folders. Just leave them in the same folder as the LibreOffice document.

### Language file path

The path where OLy looks for [language files](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#language-file). Usually, there is no need to change the default setting. 

### Template path

The path where OLy looks for [templates](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Tutorial#templates). Again, there is no need to change the default setting. 

Like include files, templates received from other users can be placed in the folder of the containing Office document. When opening an OLy object, here is the first place where OLy looks for a matching template. 

If no template with the right name is found there, OLy looks in the template folder specified above. `*.ly`files located here will be presented in the template list of the Editor window. All templates you need for creating new OLy objects should be placed here.

In addition, if the template folder doesn't contain a matching file, OLy will search in its subfolder(s).  
Templates in subfolders are recognized, but they won't be listed in the Editor window.  
If you have old templates that might still be used by some existing documents but not needed for creating new OLy objects, subfolders are a good place for them.

### Include template in OLy object

Select if you want to turn this feature on or off by default. The setting is valid for all document types.

OLy can save the content of the current template file inside an OLy object. This feature is described here:  
[Understanding templates - Include template in OLy object](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Understanding-templates#include-template-in-oly-object)


### Ext. Editor Executable

Here you can specify the executable file of an [external text editor](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Advanced-features#using-an-external-editor). With the "Select" button you can use a dialogue window from your OS to pick the right file. 

For **Windows**, the complete path must be given.   
For **Linux** and **Mac**, the name of the executable file without path should be sufficient. 

### Temporary file in document folder

OLy always looks for include files in the folder of the containing LibreOffice document (so there is no need to put that folder into the include statement.)  
However, an external editor cannot know the document's location and thus won't find any include files from there.

Therefore this option allows to put the temporary file for the external editor into the same folder as the containing document (instead of the system's standard "temp" folder).  
Then LilyPond finds all include files which are now in the same folder, and you can compile your snippet from within your external editor without problems.

**Attention:** With this option selected, files whose names start with `OOoLilyPondTemp` are likely to be overwritten. 
 
After successful compiling, `OOoLilyPondTemp.ly` and other files matching `OOoLilyPondTemp*.*` are erased. However, if OLy is aborted without hitting the "LilyPond" button, those temporary files can still be left in the document's folder. You can manually delete them, there is no need to keep them.


### External PDF to SVG conversion command

As of Version 0.5.11, OLy supports calling an external PDF-to-SVG conversion software. Its command line can be configured here.  
A detailed explanation can be found in [File formats: PDF to SVG](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#pdf-to-svg). 

### LilyPond Executable

Here you should specify the executable file of your LilyPond installation. With the "Select" button you can use a dialogue window from your OS to pick the right file. 

For **Linux**, a simple `lilypond` without path should be sufficient.

On **MacOS**, you should enter: 
`/Applications/LilyPond.app/Contents/Resources/bin/lilypond`

On a **Windows** system, you need to specify `lilypond.exe` preceeded by its path (eventually  
`C:\Program Files (x86)\LilyPond` on 64-bit Windows or  
`C:\Program Files\LilyPond` on 32-bit Windows systems).  
From there, proceed to the sub-folder  `\bin`. (For some older LilyPond versions, it might be <code>\usr\bin</code>)  
**Attention:** As of LilyPond 2.23.5, there are no more installers. Instead, you have saved the entire LilyPond folder to a location of your choice. Specify that location here.  
**Example:** Let's assume, you've downloaded a folder named `lilypond-2.26.0` and placed it inside `C:\Portable`, the correct path reads  
`C:\Portable\lilypond-2.26.0\bin\lilypond.exe`.

Every time you close the Config dialogue with the [OK] button, the version of your LilyPond executable is determined and remembered.  
This version number is displayed here in the Config dialogue above the "Select" button. 


### Ignore messages from LilyPond

If LilyPond reports errors or warnings during compilation, the OLy window will remain open and will display them. 

By turning on this option, you can suppress those messages. Then, OLy will insert the resulting image (although it might not look as intended) into your Office document and close the OLy editor window.

Only if no image could be created at all, this will be indicated by an error message.

## Format

![format-dropdown-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/format-dropdown-08.png)

* **Format**: This dropdown box lets you choose which graphic file format OLy will use to insert musical snippets into your document.  
* For PNG images, you can specify a **Resolution**. For good results, this value should at least be 300.  
* **Transparent background**: You also have an option to get transparent pixels instead of opaque white pixels in PNG images.  
* For SVG files, OLy can **Add missing "pt" unit**s. Activating this option can help if SVG images are too small compared to those that use a different file format.  
(For details see [https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#svg-images-are-too-small-in-comparison-to-other-image-formats](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Troubleshooting#svg-images-are-too-small-in-comparison-to-other-image-formats) )
  
There is a dedicated page for this subject: [File formats](https://github.com/OOoLilyPond/OOoLilyPond/wiki/File-formats#file-formats).

## Buttons

![config-buttons-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-buttons-02.png)

### Restore Templates
restores the original templates delivered with OLy.  
(Attention, this takes place immediately, not just after clicking "OK".)  
Your current template files will be **backed up** in a new folder, so nothing will be lost if you accidentally hit this button.  
This new folder will be created at the same location and will be named according to the scheme  
`Templates_YYYY-MM-DD_hh-mm-ss` indicating the actual date of its creation. 

You can delete that folder if you don't need to keep it. 

### Restore Language files
restores the original language files delivered with OLy. As above, this happens immediately, and current language files are backed up in a new folder.

### Reset to Default
Reset all controls in the configuration dialogue to their built-in default values.

### OK
Saves and applies the changes, then closes the dialog.
