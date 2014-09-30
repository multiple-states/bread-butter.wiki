# Snippits are now Deprecated as of version 0.9.1

---

A snippets system has been started to include more common elements of code (like menus).  
The files for snippets are kept in _src > snippets_  

# Quick guide to adding a snippet

1. Uncomment the relevant snippet from the _copy:snippets_ task in the gruntfile
1. Include the snippet within your markup. It will be complied once you run grunt to your app > modules folder
1. If the snippet has a less file uncomment the relevant less file for your snippet at the top of src > less > modules.less
1. Check the php file to see if there is any _jQuery_ within it. If so move it to your src > js> custom.js file
1. If the snippet has a seperate _Javascript_ file uncomment the relevant file from the _uglify:snippets_ and _jshint_ tasks in gruntfile.js
1. Run `grunt`

# More detail on the snippet system

## The markup

The snippet needs to be added to the _copy:snippets_ task in the gruntfile (starts on around line 7). There is a commented out list of all snippets so you can just remove the comments for the snippet you want to include and delete the rest.

The markup for a snippet can then be included within your page templates. Here is a list of includes you can use for current snippets:  
`<?php include ( SITE_ROOT . '/modules/menu-d-float.php' ) ?>`  
`<?php include ( SITE_ROOT . '/modules/menu-d-sticky.php' ) ?>`  
`<?php include ( SITE_ROOT . '/modules/menu-m-flyout.php' ) ?>`  
`<?php include ( SITE_ROOT . '/modules/holding-page-head.php' ) ?>`  
`<?php include ( SITE_ROOT . '/modules/google-map.php' ) ?>`  

## Styles

The less file for a snippet needs to be included in your modules.less file. There is a commented out list of all snippet imports in the top of that file so you can just remove the comments for the snippet you want to include and delete the rest.

## Javascript/jQuery

Snippets that require small bits of _Javascript_ or _jQuery_ have this included in their php file. You will need to move this from there into your src > custom.js file. 

Snippets that have more extended javascript have their own js file. There is a commented out list of these snippets within the _uglify:snippets_ and _jshint_ tasks in the gruntfile. Uncomment your snippet and run `grunt` to minify and compile the files into your app > js folder. Then you can add a link to the minified file within your markup.  

Below is a list script references for js snippets that you can use in your markup:  
`<script src="<?php echo $site_url ?>/js/google-map.min.js"></script>`  

# A list of the snippets

### Float menu  

Description:  
A standard menu bar that displays on desktop. This should be incuded somewhere in your header.php file.

Files:  
src > snippets > menu-d-float.php  
src > snippets > menu-d-float.less  

###  Sticky menu  

Description:  
A fixed menu bar that displays on desktop This should be incuded somewhere in your header.php file.  

Files:  
src > snippets > menu-d-sticky.php  
src > snippets > menu-d-sticky.less  

### Fly out menu

Description:  
A fly out menu bar that displays on mobile. This needs to be included in the footer.php file right after the closing bracket for the _page-holder_ div. It does have _jQuery_ within the php file so that needs to be pulled out and put into the custom.js file.  

Files:  
src > snippets > menu-m-flyout.php  
src > snippets > menu-m-flyout.less  

### Holding page head

Description:  
A centered head to use for holding pages. This should replace the header markup within header.php. It does have _jQuery_ within the php file so that needs to be pulled out and put into the custom.js file.  

Files:  
src > snippets > holding-page-head.php  
src > snippets > holding-page-head.less  

### Google map

Description:  
A google map with some default styles applied to it. This can be used anywhere you like.  

Files:  
src > snippets > google-map.php  
src > snippets > google-map.js 