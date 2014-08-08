# Welcome to the Bread and Butter wiki.  
Current version: 0.9.0 (beta)

## General description:  
This starter template is a good place to start for building the type of sites we generally build. It simplifies the setup of a site by including the bare minimum we begin with. Namely it has a custom inclusion of bootstrap for a grid framework and a simple grunt build setup. It also includes snippets for reuseable elements we use in many sites, ie. menus.

## Contents:

[Styling and the grid](https://github.com/willmcl/php-starter-template/wiki/Styling-and-grid)  
[Typography](https://github.com/willmcl/php-starter-template/wiki/typography)  
[The grunt build setup](https://github.com/willmcl/php-starter-template/wiki/the-grunt-build-setup)  
[Snippets](https://github.com/willmcl/php-starter-template/wiki/snippets)  
[Modules](https://github.com/willmcl/php-starter-template/wiki/modules)  
[Other useful things to know](https://github.com/willmcl/php-starter-template/wiki/other-useful-things-to-know)

## Install instructions for a new project from a zip folder

1. Download the source as a zip from the project page and copy the contents into you project folder
1. Open Terminal and initialize git for your new project  
`$ git init`
1. Navigate to src > less  
`$ cd src/less`
1. Remove the existing bootstrap folder  
`$ rmdir bootstrap`
1. Force add the bootstrap submodule from the top level of the working tree (site root).  
NOTE: We have to force it as there is already a submodule declared in the .gitmodules file but as we download the starter template as a zip it is not registered to our newly created git repository for the new project.  
`$ cd ../..`  
`$ git submodule add --force https://github.com/twbs/bootstrap.git src/less/bootstrap`  
1. Set your the site url in functions.php to point to your project folder - See [Other useful things to know](https://github.com/willmcl/php-starter-template/wiki/other-useful-things-to-know)
1. Commit the new project  
`$ git add -A`  
`$ git commit -m"Initial commit. Project set-up."`    
1. Set a new remote repository. You will need to set up a remote repository. We use either github or bitbucket.  
`$ git remote set-url origin git://new.url.here`
1. Push the project to this repository  
`$ git push -u origin --all`
1. Install grunt and the grunt dependencies - See [The grunt build setup](https://github.com/willmcl/php-starter-template/wiki/the-grunt-build-setup)
