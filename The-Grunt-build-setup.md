The structure of Bread and Butter depends heavily on _Grunt_. We use it to compile all of our various src files into the 'app' folder. 

The best way to understand all of the tasks is to go through grunfile.js as it is very heavily commented and we don't want to repeat ourselves here. 

## Installing grunt within your project folder

You will have to install _Node.js_, _Node package manager_ and _Grunt_ on your machine if you have not already.

Node - http://nodejs.org/  
Node Package Manager - https://www.npmjs.org/  
Grunt - http://gruntjs.com/

You then have to install the dependencies within your project folder. Do this by running the following two commands:

`npm install grunt`  
`npm install grunt-contrib-copy grunt-contrib-uglify grunt-contrib-jshint grunt-contrib-less grunt-contrib-cssmin grunt-contrib-watch grunt-autoprefixer grunt-contrib-clean grunt-pixrem grunt-bower-concat load-grunt-tasks`  

## Using grunt within your workflow

### The path template

On line 5 in gruntfile.js is where you can set the destination folder for your app, build and src folders. You can change this to wherever you would like the application to be kept. We use it throughout the file as `<%= config.app %>`, `<%= config.src %>` or `<%= config.dist %>`.

### Grunt

Run `grunt` on the command line to compile your src files into the app folder.

### Grunt clean

Run `grunt clean` on the command line to clean out your app folder. Be careful with this one. It will be fine if you are using the correct Bread and Butter workflow and only working in the src folder but only you and the lord above know if that is the case.

It is set using the path template.

### Grunt watch

Run `grunt watch` on the command line when working. This will compile your files automatically as you save them in your src folder.

There is a livereload option set in the _grunt watch_ task but you need to install an extension on your browser for it to work. 
Get them here: http://feedback.livereload.com/knowledgebase/articles/86242-how-do-i-install-and-use-the-browser-extensions-

If you create a new file or delete an old one you will need to stop the _grunt watch_ task and run:  
`grunt clean` and then  
`grunt`
