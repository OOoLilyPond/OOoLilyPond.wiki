# Tutorial

Once you have done all [Installation](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Installation#installation) steps, this page will guide you through your first steps with OLy.

>[Launching for the first time](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Tutorial#launching-for-the-first-time)  
[How to work with OLy](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Tutorial#how-to-work-with-oly)  
[Templates](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Tutorial#templates)  
[Language settings](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Tutorial#language-settings)  

<h2>Launching for the first time</h2>

Here we go: Create a new Writer document and **click the OLy button**. 

![OLy button](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/oly-button-01.png)

At the very first launch you will get two message boxes telling you that some folders ("language" and "templates") have been created.  
Just click "OK" to close the message boxes. Next time they won't show up again.

Also don't worry if one message box says that LilyPond could not be executed. Again, just click "OK". We'll fix that in a moment.

Now you should see the OOoLilyPond **Editor window**.

![Editor two-buttons](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/editor-two-buttons-03.gif)

By the way: OLy's Editor window does not have a "**Cancel**" or "**Abort**" button.  
In case you want to close the Editor without doing / saving / changing anything, you can click the standard window control "x" at the top right corner - or simply hit the `Esc` button on your keyboard.  
![editor-closing](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/editor-closing-01.gif)  

That being said, for now the Editor window should remain open.  
If you already closed it, just click the "OLy" button again. 

First, let's open the configuration dialog by clicking the "Config" button at the bottom.

![Editor two-buttons](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/editor-two-buttons-04.gif)

A new window will pop up:

![Config basic](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-basic-07.gif)

Of course, you need to have LilyPond installed on your system. In the "LilyPond Executable" field, **you need to specify the executable file for LilyPond**. On startup, OLy has tried to guess its correct (default) location.  
If that worked without problems, you can read what LilyPond version has been found above the "Select" button (as in the picture above).  
If it didn't work, you already got an error message. In that case, you will have to correct it manually.

* For a **Windows** system, you need to know the program folder (eventually  
<code>C:\Program Files (x86)\LilyPond</code> on 64-bit Windows or  
<code>C:\Program Files\LilyPond</code> on 32-bit Windows systems).  
In the subfolder <code>\bin</code> you will find the executable file <code>lilypond.exe</code>. (For some older LilyPond versions, it might be <code>\usr\bin</code>)  
If you have installed LilyPond to a different location, enter it here. The "Select" button launches a dialogue that helps you to pick the right file.  
**Attention:** As of LilyPond 2.23.5, there are no more installers. Instead, you have saved the entire LilyPond folder to a location of your choice. Specify that location here.  
**Example:** Let's assume, you've downloaded a folder named `lilypond-2.24.0` and placed it inside `C:\Portable`, the correct path reads  
`C:\Portable\lilypond-2.24.0\bin\lilypond.exe`.

* For **MacOS**, the location should read:  
`/Applications/LilyPond.app/Contents/Resources/bin/lilypond`  
(At the moment, OLy is not aware of running on a Mac, so you'll have to enter that location yourself.)

* If you are working with **Linux**, relax and smile. Usually, you simply need to specify <code>lilypond</code> as command, without any path settings.


For the moment, all remaining settings can be left at their default values. In case you've messed up anything, there's also a "Reset to Default" button.

At the right bottom, **click "OK" to apply the settings** and close the dialog. 

(If this results in an error message "LilyPond cannot be executed", you should re-open the Config dialog by clicking the "Config" button again and make sure that "LilyPond Executable" provides the correct command.)  
  
P.S.: Just like the Editor window above, the Config dialogue has no "**Cancel**" button. To discard your changes, click the top right "x" or hit the `Esc` button.  
  
![config-closing](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/config-closing-01.gif)  

<h2>How to work with OLy</h2>

Now you are back in the main **Editor window**. It contains some sample code, so just **click the "LilyPond" button** at the bottom right.

In the background, LilyPond is now translating the code into a graphic file which will be inserted into Writer. The code itself is invisibly attached to the image and saved inside the document.

After a few seconds, the editor window should disappear, and a newly created image should show up.  
(If you are running LilyPond for the very first time _or_ if you have installed or removed some fonts, it can take significantly longer because LilyPond has to rebuild a _font cache_. Just have a little patience, this only applies to the first time.)

If you want to **modify an existing OLy object**, click on it to select it in Writer. Then, hit the "OLy" button.

![editor object](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/editor-object-03.gif)

The Editor window will show the code as it has been entered before. Here you can modify it, e.g. change some pitches (there's also no need to keep the comments) and click the "LilyPond" button again. OLy will generate a new image and replace the old one. 
 
**As of OLy 1.1.11**, there is an alternative way to edit an existing OLy object: 
right-click on it, and in the context menu that shows up now, click on the "OOoLilyPond" entry at the top. 

![context-menu-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/context-menu-01.gif)

**To insert a new OLy object**, just make sure that no existing object is selected when hitting the "OLy" button.

In Writer and Calc, the OLy editor window offers you some "Anchor" and "Wrap" (Writer only) settings that determine how the resulting image will be placed into the page content. These are the same settings you probably know from Writer or Calc when formatting images inside a text document or spreadsheet.  

**When LilyPond reported errors during compilation**, the editor window will remain open and display LilyPond's error messages at the bottom.   
If possible, the blinking cursor will be placed at the location where LilyPond has found an error. 

Use the arrow buttons `<` and `>` to switch to the previous / next error.

![editor-error-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/editor-error-01.png)

Some errors can even prevent LilyPond from producing any image at all. In that case, a default "OLy" picture is inserted instead.  

![default-image-01](https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/default-image-02.gif)  

If you have closed the editor window, you can select this replacement image and launch OLy again. Now you can correct the error... hopefully.  ;-)

<h2>Templates</h2>

In the Editor window, you might have noticed that you were not presented an entire LilyPond file, but **only an excerpt of it**. This is because OLy always works with a *template*. 

The concept of templates is to **show you only relevant parts** of a LilyPond file while other parts that don't need to be changed will not be displayed. 

Let's have a look at an example: The snippet shown above is based on the template <code>Default.ly</code>. The editor window and the template content look (more or less) like this:

<a href="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/oly-fields-02.gif"><img class="aligncenter size-full wp-image-4673" src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/oly-fields-02.gif" alt="oly-fields-01" width="509" height="439" /></a>  
<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/oly-template-05.svg">

In the Editor window, there are seven text fields: the big "Code" area on top, and six additional small fields named "Line Width", "Staff Size", "Custom 1", "Custom 2", "Custom 3" and "Custom 4" by default. They contain the template parts that are enclosed by <em>tags</em>, i.e. preceeded by  
<code>%{OOoLilyPond<strong>Code</strong>%}</code>,  
<code>%{OOoLilyPond<strong>LineWidth</strong>%}</code>,  
<code>%{OOoLilyPond<strong>StaffSize</strong>%}</code>,  
<code>%{OOoLilyPond<strong>Custom1</strong>%}</code>,  
<code>%{OOoLilyPond<strong>Custom2</strong>%}</code>,  
<code>%{OOoLilyPond<strong>Custom3</strong>%}</code> and  
<code>%{OOoLilyPond<strong>Custom4</strong>%}</code> respectively,  
each of them terminated by <code>%{OOoLilyPond<strong>End</strong>%}</code>.  
(Those tags themselves are ignored by LilyPond because they are comments. In LilyPond files, <code>%{</code> and <code>%}</code> indicate the beginning and end of a *block comment*.)

The last line from the above code example changes the appearance of the editor window:  
<code>%{OOoLilyPondCustom1<strong>Label</strong>%}<strong>Transpose:</strong>%{OOoLilyPondEnd%}</code>  
It tells OLy to replace the "Custom 1" caption by "Transpose:". The comment (percent) sign at the beginning is necessary to keep the line invisible for LilyPond. As of version 0.5.12, OLy can use this mechanism to replace the caption of the _Line Width_, _Staff Size_, _"Custom ..."_ and _"Option ..."_ Fields. Older OLy versions will simply ignore that.

All remaining parts of the template stay "invisible" to the user and cannot be changed. Don't worry, you can modify existing templates and create your own.

If you want to paste ordinary code from existing `*.ly`files into OLy, use the template `Direct to LilyPond`. It only consists of a "Code" tag pair and contains no "invisible" parts at all. 

Below the code view, there is a dropdown field that lets you choose which template to use:

<img src="https://raw.githubusercontent.com/OOoLilyPond/wiki-resources/master/images/template-dropdown-03.gif">

Now you can select another template, compile (i.e. hit the "LilyPond" button) and see what you'll get.  

Just make sure you select templates *without* `SVG` in their name (usually you won't need them. They should only be used if you've switched to certain SVG formats, see [Advanced features - Other graphic file formats](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Advanced-features#other-graphic-file-formats). If you started with OLy 1.1.8 or later, you probably won't see them at all because they are "hidden" in a subfolder.)

Of course, different templates have different default code in their <em>Code</em> sections.
When switching the template, the code field always will update to the corresponding default code - as long as you haven't made any edits yet. However, this will not happen automatically if you already made any changes. To have your current code replaced anyway, click the "Default Code" checkbox.

If you want to modify templates or create your own, here is a detailed explanation of OLy's template concept: [Understanding templates](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Understanding-templates#understanding-templates).

## Language settings

The language of the user interface can be changed by selecting a [language file](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Config#language-file) in the Config dialog. 

At the moment, apart from English, there are translations into French, German and Spanish.

------

Up to here you have learned everything you need to know to use OLy. Now you can start creating exercise sheets, class tests etc.  :-)

If you want to know what else OLy can offer you beyond that, you can continue reading here: [Advanced features](https://github.com/OOoLilyPond/OOoLilyPond/wiki/Advanced-features#advanced-features).