# Troubleshooting
Here are some known problems and their solutions.

## Starting OOoLilyPond fails with an error message
**BASIC runtime error.  
An exception occurred   
Type: com.sun.star.container.NoSuchElementException  
Message: .**

If this happens, probably the user profile of LibreOffice/OpenOffice is corrupted by a bug in either Office itself or an extension.  
The solution is to reset the user profile:

1.) Uninstall OOoLilyPond via the Extension Manager.  

2.) Rename the LO profile folder as desribed here:
https://wiki.documentfoundation.org/UserProfile#Resolving_corruption 
(under "**LibreOffice 5.2 and older**"!)  
Eventually it's not necessary to delete/rename the whole profile folder. Deleting/renaming the subfolder "extensions" inside the profile folder can do the trick.  
Other customizations in your LO installation might remain untouched by that. But it will affect every LO extension you have installed, so be prepared that you have to re-install them.

3.) Reinstall OOoLilyPond