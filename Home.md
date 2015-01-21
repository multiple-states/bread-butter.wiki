# Welcome to the Bread and Butter wiki.  
Current version: 0.10.0 (beta)

## Contents:

1. [Workflow](https://github.com/multiple-states/bread-butter/wiki/workflow)
  1. [Setting your file paths](https://github.com/multiple-states/bread-butter/wiki/Setting-your-file-paths)
  1. [Bower](https://github.com/multiple-states/bread-butter/wiki/bower)
  1. [Grunt](https://github.com/multiple-states/bread-butter/wiki/grunt)
  1. [Modules](https://github.com/multiple-states/bread-butter/wiki/modules)
  1. [Snippits - _DEPRECIATED_](https://github.com/multiple-states/bread-butter/wiki/snippits)
1. [Styling and the grid](https://github.com/multiple-states/bread-butter/wiki/Styling-and-grid)
1. [Typography](https://github.com/multiple-states/bread-butter/wiki/typography)
1. [Updating](https://github.com/multiple-states/bread-butter/wiki/updating)

## General description:  
This starter template is a good place to start for building the type of sites we generally build. It simplifies the setup of a site by including the bare minimum we begin with. 

* It uses the task automator [Grunt](http://gruntjs.com/) for an easy build setup
* It uses the package manager [Bower](http://bower.io/) to install dependencies like jquery and modernizer 
* It uses the [Bootstrap](http://getbootstrap.com/) framework for a mobile first responsive grid system
* It is designed to be used with a [module based workflow](https://github.com/multiple-states/bread-butter/wiki/workflow) for all your website elements
* It uses the css pre-processor [Less](http://lesscss.org/) for more powerful styling

Make sure you read through this wiki before diving into the project. If you have no experience with the technologies listed above don't be afraid, it is all dead easy after you read the wiki and do a little research on those technologies. We promise.

As this template is built with php you need to use [MAMP](http://www.mamp.info/en/) to run it on your local machine. You also need to have some experience with [Git](http://git-scm.com/). If you don't have any experience with _Git_ then take the time to learn it... Change your life that will.

## Install instructions for a new project

If you are are setting up a brand new project follow the steps below. 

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
1. Install and setup bower - See [Bower](https://github.com/willmcl/bread-butter/wiki/bower)
1. Install grunt and the grunt dependencies - See [Grunt](https://github.com/willmcl/bread-butter/wiki/grunt)

## Install instructions for an existing project

If you are coming into a project that has already been setup and are wanting to work on it locally follow the steps below. 

1. Clone the project to your local machine  
`$ git clone path_to_the_remote_repository`
1. Navigate to the new project folder  
`$ cd path_to_the_newly_cloned_project_folder`
1. Add your IP and project location to src/includes/functions.php
1. Install the submodules  
`$ git submodule init`  
`$ git submodule update`
1. Install Bower dependencies 
`$ bower install`
1. Install Grunt  
`$ npm install grunt`
1. Install Grunt dependencies  
`$ npm install grunt-contrib-copy grunt-contrib-uglify grunt-contrib-jshint grunt-contrib-less grunt-contrib-cssmin grunt-contrib-watch grunt-autoprefixer grunt-contrib-clean grunt-pixrem grunt-bower-concat load-grunt-tasks`
1. Run Grunt to setup your project  
`$ grunt`
1. If there are custom fonts then you will need to run the Grunt fontload task  
`$ grunt fontload`

