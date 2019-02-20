After installing **NB Figlet** create or open a text file, type a header on a line then press `Ctrl + Alt + F`, you should get something like the following:

![](images/screenshot.png)

Alternatively select some text, right click on it to bring up the context menu and choose _Figletize_ (should be after _Paste_ item) as in the following image:

![](images/context-menu.png)


## Tips
 - If no text is selected the entire line is figletized
 - If some text is selected the text from the beginning of the line up to the selected text is repeated on every generated line: this is particularly useful to maintain comment characters (e.g. `//` in Java) 
 - Figletizing words in javadoc comments is not recommended because they are re-formatted by default: either use line (`//`) or block (`/* ... */`) comments or disable comment formatting in _Tools_ > _Options_ > _Editor_ > _Formatting_ > _Java_ > _Comments_.