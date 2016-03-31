# Overview

The structure of Bread and Butter depends heavily on _Grunt_. We use it to compile all of our various source files into the _app_ folder. This forms the basis of our development workflow documented in the [Workflow](https://github.com/multiple-states/bread-butter/wiki/workflow) section of this wiki.  

We use a plugin called load-grunt-config to organise our _Grunt_ tasks. It allows all the tasks to be called in separate files. We have chosen to use this to assist with scalability and maintainability of our projects.  

Learn about load-grunt-config here: [https://github.com/firstandthird/load-grunt-config](https://github.com/firstandthird/load-grunt-config)  

Links to the relevant packages:  
Node - http://nodejs.org/  
Node Package Manager - https://www.npmjs.org/  
Grunt - http://gruntjs.com/  

## Installing Grunt - if you are setting up the project

1. You will have to install _Node.js_, _Node package manager_ and _Grunt_ on your machine if you have not already. Details above.  
1. Update your Name, Version and Repository in package.json within the root of your project.  
1. Navigate to the root of your project  
1. Install _Grunt_: `npm install grunt` (You made need to run this as admin ie. use `sudo`)  
1. Install the packages: `npm install grunt-contrib-copy grunt-contrib-uglify grunt-contrib-jshint grunt-contrib-less grunt-contrib-cssmin grunt-contrib-watch grunt-autoprefixer grunt-contrib-clean grunt-pixrem grunt-bower-concat load-grunt-config grunt-newer` (You made need to run this as admin ie. use `sudo`)  

## Installing Grunt - if you are joining a project

1. You will have to install _Node.js_, _Node package manager_ and _Grunt_ on your machine if you have not already. Details above.  
1. Navigate to the root of your project  
1. Install _Grunt_: `npm install grunt`  
1. Install the packages: `npm install grunt-contrib-copy grunt-contrib-uglify grunt-contrib-jshint grunt-contrib-less grunt-contrib-cssmin grunt-contrib-watch grunt-autoprefixer grunt-contrib-clean grunt-pixrem grunt-bower-concat load-grunt-config grunt-newer`  

## Using Grunt within your workflow  

### The path template  

We set the source, app and distribution folders for your _app_ on line 12 in gruntfile.js. By default we use three folders, _src_, _app_ and _dist_. You can change this to whatever suits. We use these paths throughout the _Grunt_ tasks by calling `<%= config.app %>`,`<%= config.dist %>` or`<%= config.src %>`.  

### Grunt  
Run `grunt` on the command line to run all the development _Grunt_ tasks. This will not minify css or js. 

### Grunt production
Run `grunt production` on the command line to run all the production _Grunt_ tasks. This will clean out your app folder and minify your css and js. 

### Grunt deploy
When you are ready to deploy your app then run `grunt deploy` and your app will be compiled into the git tracked dist folder which can then be commited to the project and deployed using a deployment tool.

### Grunt clean:app or clean:dist  
Run `grunt clean` on the command line to clean out your _app_ or _dist_ folder. Be careful with this one. It will be fine if you are using the correct Bread and Butter workflow and only working in the _src_ folder but only you and the lord above know if that is the case.  

### Grunt watch  
Run `grunt watch` on the command line when working. This will compile your files automatically as you save them in your _src_ folder. It will not minify css or js.   

We have installed [grunt-newer](https://github.com/tschaub/grunt-newer) so the watch task will only compile the file that has just been changed.  

There is a livereload option set in the _grunt watch_ task but you need to install an extension on your browser for it to work.  
Get them here: http://feedback.livereload.com/knowledgebase/articles/86242-how-do-i-install-and-use-the-browser-extensions-  

If you create a new file or delete an old one you will need to stop the _grunt watch_ task and run:  
`grunt clean` and then  
`grunt`  

## List of the tasks  
For more information go through gruntfile.js as it is very heavily commented.  

### clean  
Cleans out your _app_ folder. Be careful with this one.  

### copy  
This copies all the source files to the _app_ folder.  

### less  
This compiles the less files to one css file in the _src_ folder.  

### autoprefixer  
Adds prefixes for various browsers into the css file created by the _less_ task and saves it to either the _src_ folder.  

### cssmin  
This minifies the css file created by the _autoprefixer_ task into the _app_ folder. It also minifies and saves to the _app_ folder any fontface stylesheets in the source font folder.  

### pixrem  
Adds pixel fallbacks for our use of rem units to the style.css file created by either the _cssmin:production_ task or the _autoprefixer_.  

### bower_concat  
This grabs all the listed bower dependencies and adds them to one vendor.js file.  

### jshint  
Watches the source custom.js file and gives hints on your javascript code.  

### uglify  
Minifies our source javascript files and saves them to the _app_ folder.  