## The type scale

In order to maintain consistency across our typography we have employed a type scale method of sizing our type elements. These can all be found in the src/less/style.less file. More about type scales can be found here: [type-scale.com](http://type-scale.com/)

On line 42 we set a @font-scale variable. Then we set the sizes of all of our type elements by multiplying 1rem by that value.

## The grunt fontload task

**This fontload task has been removed in version 1.0.0**

We have written a task that makes it easy to put your fonts into your app folder. It copies over the relevant font files and also minimises the relevant css files that come with font-face kits from your src folder to your app folder.

1. Put your font-face folder to the src > fonts folder
1. Open terminal and run  `grunt fontload`
1. Include the link to the fonts now minified stylesheet that has been copied into your app folder within your head (before your main stylesheet). 

## Fontawesome

**[Fontawesome](http://fortawesome.github.io/Font-Awesome/) has been removed in version 0.9.1.**

To reinstall it use _Bower_ or insert the below in your head tag:  
`<link href="//maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css" rel="stylesheet">`