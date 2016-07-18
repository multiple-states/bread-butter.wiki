# Overview

The _Bread and Butter_ workflow is governed by the simple concept that all the files we want to edit are in the src folder and they are then distributed to a given location within the app folder using _Grunt_. The benefit of this is that we can distribute our application to many locations very easily. 

## An example

We have built the site as a static page build and now we want to convert it to a theme in Wordpress. Instead of manually moving and renaming all the files from the app folder to a theme folder deep in the WordPress wp-content folder we simply follow these three steps:  

1. Run `grunt clean` on the command line to clean out the app folder.  
1. Change the path template (see [here](https://github.com/willmcl/bread-butter/wiki/the-grunt-build-setup)) in gruntfile.js to point to the new theme folder.  
1. Re-compile it by running `grunt` on the command line.  

Ta da! Now we can effortlessly continue the other necessary steps to convert the static site to wordpress whilst keeping our app folder neat and tidy and retaining a tidy project history with git. Woo!

## Conclusion

So no matter what sort of site you are building follow the simple rule below:

**Always work in the src folder. Never in the app folder.**

# Technical workflow information

1. [Setting your file paths](https://github.com/multiple-states/bread-butter/wiki/Setting-your-file-paths)
1. [Bower](https://github.com/multiple-states/bread-butter/wiki/dependencies-with-bower)
1. [Grunt](https://github.com/multiple-states/bread-butter/wiki/the-grunt-build-setup)
1. [Extend](https://github.com/multiple-states/bread-butter/wiki/extend)
1. [Modules](https://github.com/multiple-states/bread-butter/wiki/modules)
1. [Snippits - _DEPRECIATED_](https://github.com/multiple-states/bread-butter/wiki/snippits)