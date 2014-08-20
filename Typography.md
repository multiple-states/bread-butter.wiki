## The grunt fontload task

We have written a task that makes it easy to put your fonts into your app folder. It copies over the relevant font files and also minimises the relevant css files that come with font-face kits from your src folder to your app folder.

1. Put your font-face folder to the src > fonts folder
1. Open terminal and run  `grunt fontload`
1. Include the link to the fonts now minified stylesheet that has been copied into your app folder within your head (before your main stylesheet). 

## Fontawesome

[Fontawesome](http://fortawesome.github.io/Font-Awesome/) is already added to the project via this line in includes > header.php:  
`<link href="//maxcdn.bootstrapcdn.com/font-awesome/4.1.0/css/font-awesome.min.css" rel="stylesheet">`

Find out how to use this easy-peasy icon library [here](http://fortawesome.github.io/Font-Awesome/) or remove that line from the header if you hate icons being easy (or just don't want to use those ones).