Welcome to the Website_creator wiki!

The key idea is to focus on the things that really matter when you create a website.
To realize this, the following features are available.
### Separate development from release
Each project has a __dev__ and a __release__ folder. 

The files inside the __release__ folder are created automatically and may not be changed. Here are only the files that are necessary for the website and some files are even compromised to speed up loading times.

Inside the __dev__ folder is all the cool stuff. It is well structured and files may be added and edited here. One advantage of the dev folder is, that it is possible to separate data from markup and style.

 ### Separate data from HTML and style
When you choose the _web\_data_ template at [init](https://github.com/JulianSobott/Website_creator/wiki/Setup-new-website), there are two folders created: __Data__ and __Web__. Inside the __Web__ folder is all your markup and styling. In your HTML files, you add placeholders that are replaced by the appropriate data on release. To read more about this, visit the [[Parse data]] page.

### Include HTML/js files
Sometimes it is useful to split an HTML or js code into multiple files. For example to keep a clean structure or make code reusable. You can add certain keywords inside a file to include another file. This way multiple files in __dev__ are merged into one file containing all the other files' content in __release__. A useful example is, to write one header and include it to all files. To read more about this, visit the [[Including]] page.

### Templates
Templates are an easy way to predefine common structures. So if you want to create a folder structure with optionally some predefined files, you can add a template. Every time you want to create this structure you can call this template. Predefined templates can also contain placeholders which are replaced on creation. To read more about this, visit the [[Templates]] page.

### Executable code in HTML
> This feature is in the development process and is only available in the _EXE_html_ branch!

It is possible to add executable code inside your html file. This code will be executed either on release or when you parse data to html. Currently it is mainly for loops. Execution means, processing the statements and parse them into html.<br>
Example:<br>
html file:<br>
`<ul>`<br>
`  for i, child in {children}{`<br>
`    <li {i}>{child}</li>`<br>
`  }`<br>
`</ul>`<br>
Replaceables: `{"children": ["Maik", "Anna"]}`<br>
Compiles to html file:<br>
`<ul>`<br>
`<li 0>Maik</li>`<br>
`<li 1>Anna</li>`<br>
`</ul>`<br>

To read more about this visit the [[Executable code in HTML]] page.


