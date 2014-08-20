## Overview
We use _Less_ for styling and compile it using _Grunt_. _Less_ is a preprocessing language that is great fun and makes css much more powerful. find out how to use it [here](http://lesscss.org/). 

In order to write our css using less we need to be compile it on the fly. For this we use _Grunt_. Read about Grunt and the tasks we have written in the Grunt section of the wiki [here](https://github.com/multiple-states/bread-butter/wiki/the-grunt-build-setup).  

We have followed the SMACCS methodology for styling. It is documented here: [smacss.com](http://smacss.com/). To that end our less/css is split into five separate files: style.less, layout.less, module.less, state.less, theme.less. Style.less has the base styles within it and includes all the other files after the base styles are set. Therefore style.less is the only file that _Grunt_ has to compile and minify.  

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

## Mixins

We have used mixins for the sizing of fonts, padding, margins and width using rem units and then providing a pixel fallback for older browsers. The source for this is [here](http://css-tricks.com/snippets/css/less-mixin-for-rem-font-sizing/) and [here](https://gist.github.com/pibby/8066094) The mixin file can be found in src > less > mixins > rem-units.less  

If you want to add a font size use the below code. Use whole numbers as the rem units you would like to set:  
`.font-size( 2 );`  

If you want to add padding or margins use any of the below. This will not work with padding:auto or margin:auto so declare these separately. Use whole numbers as the rem units you would like to set:  
```
.pad( 1.5, 2, 1.5, 2 );
.padding ( 2 );
.pad-top( 2 );
.pad-right( 2 );
.pad-bottom( 2 );
.pad-left( 2 );
```

```
.mar( 1.5, 2, 1.5, 2 );
.margin ( 2 )
.mar-top( 2 );
.mar-right( 2 );
.mar-bottom( 2 );
.mar-left( 2 );
```
If you would like to set the width of something in rem (this should be unusual as percentages is preferred) use this:  
`.width( 3 );`


##Pattern & Modules
To ensure you have no conflicts with elements on your site we have a single page (/pattern.php) that contains all HTML elements and modules of the site.

Each module should be created as a separate file in the src > modules directory and included with PHP on the pattern.php page.

`<?php include( SITE_ROOT . 'modules/module.php' ) ?>`