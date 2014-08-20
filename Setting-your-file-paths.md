## local and remote urls
So you can actually see something in your browser you will need to set your site url and site root variable within the includes > functions.php file. 

We have added them within php _if_ statements that rely on your ip address. This means you can set different ones for each collaborator on the project and then one for your staging server. 

Add your ip address to one of the _if_ conditions and then set your site url and site root within that condition.  

If you don't know your ip address then navigate to http://localhost/your-project-file/test.php and the browser will reveal all!

```
if ( $ip == 'yourip' ) 
  {

    $site_url = "http://localhost/your-project-folder/app";

    define('SITE_ROOT', '/path-to-your-root-folder/app');
  
  } else {

    $site_url = "http://staging-url/app";

    define('SITE_ROOT', '/path-to-staging-root-folder/app');

  }
```