# Welcome to the Bread and Butter wiki.  
Current version: 0.9.0 (beta)

## Contents:

[Workflow](https://github.com/multiple-states/bread-butter/wiki/workflow)  
[Setting your file paths](https://github.com/multiple-states/bread-butter/wiki/Setting-your-file-paths)  
[Styling and the grid](https://github.com/multiple-states/bread-butter/wiki/Styling-and-grid)  
[Typography](https://github.com/multiple-states/bread-butter/wiki/typography)  
[Dependencies with Bower](https://github.com/multiple-states/bread-butter/wiki/dependencies-with-bower)
[The grunt build setup](https://github.com/multiple-states/bread-butter/wiki/the-grunt-build-setup)  
[Extend](https://github.com/multiple-states/bread-butter/wiki/extend)  
[Modules](https://github.com/multiple-states/bread-butter/wiki/modules)
[Snippits](https://github.com/multiple-states/bread-butter/wiki/snippits) 

## General description:  
This starter template is a good place to start for building the type of sites we generally build. It simplifies the setup of a site by including the bare minimum we begin with. 
* It uses a [Grunt](http://gruntjs.com/) driven build process
* It uses [Bower](http://bower.io/) to install dependencies 
* It uses the [Bootstrap](http://getbootstrap.com/) grid system
* It utilises a module based workflow for site elements
* It uses [Less](http://lesscss.org/)

Make sure you read through this wiki before diving into the project especially if you have no experience with _Grunt_ or _Less_. But don't be afraid if you don't have that experience it is all dead easy after you read the wiki and do a little research on those technologies. We promise.

As this project is built with php you need to use [MAMP](http://www.mamp.info/en/) to run it on your local machine. You also need to have some experience with [Git](http://git-scm.com/) if you don't then have a read about it on the link. Change your life that will.

## Install instructions for a new project from a zip folder

1. Download the source as a zip from the project page and copy the contents into you project folder
1. Open Terminal and initialize git for your new project  
`$ git init`
1. Navigate to src > less  
`$ cd src/less`
1. Remove the existing bootstrap folder  
`$ rmdir bootstrap`
1. Force add the bootstrap submodule from the top level of the working tree (site root).  
**NOTE:** We have to force it as there is already a submodule declared in the .gitmodules file but as we download the starter template as a zip it is not registered to our newly created git repository for the new project.  
`$ cd ../..`  
`$ git submodule add --force https://github.com/twbs/bootstrap.git src/less/bootstrap`  
1. Set your the site url and site root variable in functions.php to point to your project folder - See [Setting your file paths](https://github.com/multiple-states/bread-butter/wiki/Setting-your-file-paths)
1. Commit the new project  
`$ git add -A`  
`$ git commit -m"Initial commit. Project set-up."`    
1. Set a new remote repository. You will need to set up a remote repository. We use either github or bitbucket.  
`$ git remote set-url origin git://new.url.here`
1. Push the project to this repository  
`$ git push -u origin --all`
1. Install grunt and the grunt dependencies - See [The grunt build setup](https://github.com/willmcl/bread-butter/wiki/the-grunt-build-setup)

## Quick Install instructions for an existing project from GIT clone

# Set Project Directory based on your IP

Add your IP and project location to src/includes/functions.php

# Install submodules

`$ git submodule init`

`$ git submodule update`

# Install Bower

`$ npm install -g bower`

# Install packages 

`$ bower install JQuery`
`$ bower install Modernizer`

# Install Grunt

`npm install grunt`

`npm install grunt-contrib-copy grunt-contrib-uglify grunt-contrib-jshint grunt-contrib-less grunt-contrib-cssmin grunt-contrib-watch grunt-autoprefixer grunt-contrib-clean grunt-pixrem grunt-bower-concat`

# Run grunt default task to get your project app setup

`grunt`

