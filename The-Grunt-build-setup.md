Uses grunt to compile the less files, minify the css and js and compile into the 'app' folder. The gruntfile.js has pretty decent comments.

You will have to install Node.js, Node package manager and Grunt if you have not already.

Node - http://nodejs.org/  
Node Package Manager - https://www.npmjs.org/  
Grunt - http://gruntjs.com/

You will have to install (using 'npm install packagename' in the command line) these dependencies within your project folder to begin using the the grunt commands:

`npm install grunt`  
`npm install grunt-contrib-copy grunt-contrib-uglify grunt-contrib-jshint grunt-contrib-less grunt-contrib-cssmin grunt-contrib-watch grunt-autoprefixer`  

Use "grunt watch" when developing as this will automatically compile your less. There is a livereload option set in the watch task but you need to install an extension on your browser for it to work. 
Get them here: http://feedback.livereload.com/knowledgebase/articles/86242-how-do-i-install-and-use-the-browser-extensions-