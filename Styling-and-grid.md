## Overview
We use _Less_ for styling and compile it using _Grunt_. _Less_ is a preprocessing language that is great fun and makes css much more powerful. find out how to use it [here](http://lesscss.org/). 

In order to write our css using less we need to be compile it on the fly. For this we use _Grunt_. Read about Grunt and the tasks we have written in the Grunt section of the wiki [here](https://github.com/multiple-states/bread-butter/wiki/the-grunt-build-setup).  

We have followed the SMACCS methodology for styling. It is documented here: [smacss.com](http://smacss.com/). To that end our less/css is split into five separate files: style.less, layout.less, module.less, state.less, theme.less. Style.less has the base styles within it, however they are mostly blank. You can fill these in on a per project basis. The style.less file includes all the other files after the base styles are set. Therefore style.less is the only file that _Grunt_ has to compile and minify.  

##Bootstrap
We have used bootstrap for the grid: [getbootstrap.com](http://getbootstrap.com/)  
We use the mixins that bootstrap recommends for the grid. Take some time to read through the usage of those mixins if you are unfamiliar with how they work. Details can be found [here](http://getbootstrap.com/css/#grid-less).

Bootstrap is added as a git submodule within src>less>bootstrap  

Use:  

`$ git submodule init  `

`$ git submodule update  `

when cloning this for the first time.  

If you are downloading this as a zip in order to begin a new project follow the install guide at the beginning of this wiki as the steps for initialising the submodules is a little different in that scenario.  

Because we don't want all of bootstrap, just the grid we have built our own custom version by importing only the less files we want at the top of our style.less file. 

## REM
In short we use REM units in our .less files and then add fallback PX units automatically with a grunt task [pixrem](https://github.com/robwierzbowski/grunt-pixrem).

##Pattern & Modules
To ensure you have no conflicts with elements on your site we have a single page (/pattern.php) that contains all HTML elements and modules of the site.

Each module should be created as a separate file in the src > modules directory and included with PHP on the pattern.php page.

`<?php include( 'modules/module.php' ) ?>`