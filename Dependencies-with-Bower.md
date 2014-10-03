Dependencies with _Bower_

## What is bower 
[Bower](http://bower.io/) works by fetching and installing packages from all over, taking care of hunting, finding, downloading, and saving the stuff you’re looking for. Bower keeps track of these packages in a manifest file, bower.json. 

## How we use it
Currently we us it to install javascript libaries. 

Included as standard:
1. [JQuery](http://jquery.com/)
1. [Modernizer](http://modernizr.com/)

The relavent .js files in these libaries are concatenated in to one minifiyed file vendor.min.js and placed in the src/js and app/js folder

## Bower setup
# Install Bower
Bower is a command line utility. Install it with npm.

`$ npm install -g bower`

# Install packages
Install packages with $ bower install <package>. 

1. `$ bower install JQuery`
1. `$ bower install Modernizer`

Bower installs packages to bower_components/.