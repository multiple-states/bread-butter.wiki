## Mixins

We have set the size of fonts using this mixin:

```
.font-size(@sizeValue) {
  @remValue: @sizeValue;
  @pxValue: (@sizeValue * 14);
  font-size: ~"@{pxValue}px";
  font-size: ~"@{remValue}rem";
}
```

To be specific when declaring a font size instead of using:

`font-size: 2rem`

use this:

`.font-size(2)`

The source for this is [here](http://css-tricks.com/snippets/css/less-mixin-for-rem-font-sizing/)

## The grunt fontload task

We have written a task that makes it easy to put your fonts into your app folder. It copies over the relevant font files and also minimises the relevant css files that come with font-face kits from your src folder to your app folder.

1. Put your font-face folder to the src > fonts folder
1. Open terminal and run  `grunt fontload`
1. Include the link to the fonts now minified stylesheet that has been copied into your app folder within your head (before your main stylesheet). 

**Note:** [Fontawesome](http://fortawesome.github.io/Font-Awesome/) is already added to the src > fonts folder so when you run _grunt fontload_ this will be added to your app folder. If you don't want to use fontawesome then you can remove it from the src > fonts folder and remove the file from the cssmin:fontload task in the gruntfile (around line 108).