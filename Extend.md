To speed up your build we have created several modules that can be used easily added to your build such as fly out menus and google maps. These extentions are stored on GitHub as Gists.

Gist is a simple way to share snippets and pastes with others. All gists are Git repositories, so they are automatically versioned, forkable and usable from Git.

# Quick guide to adding a Gist

1. Select the Gist you want to use and click on the link
1. Depending on the Gist save the .php file as a module or include it in your markup. It will be complied once you run grunt to your app > modules folder. For new files run `grunt clean` then `grunt`
1. If the Gist has a less file copy and paste this in your src > less > modules.less
1. If there is a .JS file in the Gist add any _jQuery_ or _Javascript_ to your src > js> custom.js file
1. If the Gist requires a seperate _Javascript_ file add the relevant file to _uglify_ and _jshint_ tasks in gruntfile.js
1. Run `grunt`

# More detail on Gists

## Styles

The less file for a snippet needs to be included in your modules.less file.

## Javascript/jQuery

Gist's that have more extended javascript and require their own js file will need adding to _uglify_ and _jshint_ tasks in the gruntfile. Then you can add a link to the minified file within your markup.

# A list of the Gists

### Float menu  

Description:  
A standard menu bar that displays on desktop. This should be incuded somewhere in your header.php file.

Gist URL: [https://gist.github.com/k33/5635fe518a11ce0fa989](https://gist.github.com/k33/5635fe518a11ce0fa989)

Files:  
menu-d-float.php  
menu-d-float.less  

###  Sticky menu  

Description:  
A fixed menu bar that displays on desktop This should be incuded somewhere in your header.php file.  

Gist URL: [https://gist.github.com/k33/abd4e289be4966a733b9](https://gist.github.com/k33/abd4e289be4966a733b9)

Files:  
menu-d-sticky.php  
menu-d-sticky.less  

### Fly out menu

Description:  
A fly out menu bar that displays on mobile. This needs to be included in the footer.php file right after the closing bracket for the _page-holder_ div. It does have _jQuery_ within the php file so that needs to be pulled out and put into the custom.js file.  

Gist URL: [https://gist.github.com/k33/e160d649ebad625e8d0c](https://gist.github.com/k33/e160d649ebad625e8d0c)

Files:  
menu-m-flyout.php  
menu-m-flyout.less  
menu-m-flyout.js

### Holding page head

Description:  
A centered head to use for holding pages. This should replace the header markup within header.php. It does have _jQuery_ within the php file so that needs to be pulled out and put into the custom.js file.  

Gist URL: [https://gist.github.com/k33/8f3ed6d4cc8c9c50a100](https://gist.github.com/k33/8f3ed6d4cc8c9c50a100)

Files:  
holding-page-head.php  
holding-page-head.less
holding-page-head.js  

### Google map

Description:  
A google map with some default styles applied to it. This can be used anywhere you like.  

Gist URL: [https://gist.github.com/k33/f2e30d15496d9b739ad5](https://gist.github.com/k33/f2e30d15496d9b739ad5)

Files:  
google-map.php  
google-map.js 