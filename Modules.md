## How to build a module

The concept with which we build our sites is that we create a module for every element of the site. These are put into the src > modules folder, compiled into the app folder by grunt and included in areas around the site using php:

`<?php include ( SITE_ROOT . 'modules/your_module.php' ) ?>`

This means we can include the module all over the place very easily. 

In order to separate the data from the actual module markup we use variables within the module for all content. Then when we add the module to a page template we can set the variable for that particular use of the module. For example...

The module:
```
<div class="the-module">
  <h2><?php echo $moduleTitle ?></h2>
</div>
```

The code to include it in a template
```
<?php 
  $moduleTitle = 'Something';
  include ( SITE_ROOT . 'modules/your_module.php' ); 
?>
```

The extra benefit of this is that when you are converting a static site build to a CMS you can just update the variables on each use of the module to call your content in however your CMS specifies. Like this:
```
<?php 
  $moduleTitle = '<?php the_title() ?>'; //The wordpress post title
  include ( SITE_ROOT . 'modules/your_module.php' ); 
?>
```

## The example module

We have built an example module for a post preview within the starter template. Lets have a look at that.

The markup:
```
<div class="l-strip">
  <div class="l-holder">
    <div class="l-inner">
      
      <div class="post-preview">
        <h2 class="post-preview-title"><?php echo $postTitle ?></h2>
        <img clss="post-preview-img" src="<?php echo $postImg ?>" alt="<?php echo $postImgAlt ?>" >
        <p class="post-preview-content"><?php echo $postContent ?></p>
        <a href="<?php echo $postLink ?>" >Read more</a>
      </div>

    </div>
  </div>
</div>
```

The code to include with the variables defined:

```
<?php 
  $postTitle = 'Post Title';
  $postImg = $site_url . 'images/dummy.jpg';
  $postContent = 'Lorem Ipsum is simply dummy text of the printing and typesetting industry.';
  $postLink = $site_url;
  include( SITE_ROOT . 'modules/post-preview.php') 
?>
```

Here you can see the structure for the module and the variables within it and then how to include the module in our page with all the variables defined. 

Now if we wanted to switch to some Wordpress variables we would just update the code we used to include the module like so:

```
<?php 
  $postTitle = '<?php the_title() ?>';
  $postImg = '<? the_post_thumbnail( 'thumbnail' ) ?>';
  $postContent = '<?php the_content() ?>';
  $postLink = '<?php the_permalink() ?>';
  include( SITE_ROOT . 'modules/post-preview.php') 
?>
```

Voila!
