After installing **NB Figlet** create or open a text file, type a header on a line then press `Ctrl + Alt + F`, you should get something like the following:

![Results](images/screenshot.png)

Alternatively select some text and choose _Figletize_ from the _Edit_ menu or the context menu of the current editor (should be after _Paste_ item) as in the following image:

![Context menu action](images/context-menu.png)

You can change the used FIGlet font in the _Editor_ > _Figletize_ tab of the *Options* dialog:

![Plugin options](images/options-dialog.png) 


## Tips
 - If no text is selected the entire line is figletized.
 - If some text is selected the text from the beginning of the line up to the selected text is repeated on every generated line: this is particularly useful to preserve comment characters (e.g. `//` in Java).
 - The default shortcut (`Ctrl + Alt + F`) can be changed in the _Keymap_ tab of the _Options_ dialog.
 - Figletizing words in javadoc comments is not recommended because they are re-formatted by default: either use line comments(`//`), block comments (`/* ... */`) or disable comment formatting in _Tools_ > _Options_ > _Editor_ > _Formatting_ > _Java_ > _Comments_.
 - In the screenshots above the **Code Outline** plugin is used to provide the minimap on the right where figletized words can be used to aid navigation to sections of long files beside separating them into sections.