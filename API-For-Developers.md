# How can developers use the API?

One great feature about the page maker is the built in API, Developers can to create packages and add some classes and types for the software.

## Basic setup
To start you need to make a new text file, **But** Make sure to change the extension to '.package'
After it you need to write in this (NOTICE: You must put these in difrent lines, else it won't work):
<br>
`<INFO>`<br>
`</INFO>`<br>
`<FINISH>`

## `<INFO>` and `</INFO>`
Between these two you put all the info.<br> >
Methods you can to use:<br>
 - `main=[NAME].css` - If you want to add classes you must to add this at the top! You also have to add a special CSS area(look down for more info)<br>
 - `class=[CLASS_NAME]` - The name must be the same as the one in the CSS file. **Remember**! The name of the class is the same as the user will see!
 - `type=[DESPLAY_NAME];[HTML]` - This uses to add types(blocks of code), **NOTICE!** beacuse of some problems you will have to replace the '=' in the html code to ':' so `<a href="#">` will turn to `<a href:"#">`.

## Getting input from the user
This Will only work on types! not classes!<br>
There are 3 ID codes which when the software generate the files they will be replaces by the software:<br>
 - `0000` - This will replace the number with the text input
 - `0001` - This will replace the number with `class="[CLASS]"`.<br> **Notice:** when using this number you don't need to write `class="0001"`, it will do it for you so there won't be a must for a class. 
 - `0002` - This will replace the number with a link. When the user click 'Edit' than, if there is a 0002 in the file it will replace it with the link the user gave

## `<CSS>` and `</CSS>`
Between these you just "dump" your CSS code like this:<br>
`<CSS>`<br>
`[CODE HERE]`<br>
`</CSS>`
It supports all the CSS including CSS 3!

## Example for a package
Example for adding a class: [exampleClass.package](https://github.com/Itay2805/PageMaker/blob/master/resources/packages/exampleClass.package)<br>
Example for adding a type: [exampleType.package](https://github.com/Itay2805/PageMaker/blob/master/resources/packages/exampleType.package)

## comments
To set a comment you just put '#' on the start of the line.

## Command Line
To run the program in a command line you have to create a new text file, than you will want to write this: <br>
`java -jar PageMaker-3.0.0.jar`<br>
Than save the file as `Run.cmd` (**Note!** You must to put it in the same folder as the 'jar' file)