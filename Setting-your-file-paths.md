## local and remote urls
So you can actually see something in your browser you will need to set your site url and site root variable within the includes > functions.php file. We have added them within php _if_ statements that rely on your ip address. This means you can set different ones for each collaborator on the project and then one for your staging server. Just add your ip address to one of the _if_ conditions and then set your site url and site root within that condition.  

```
if ( $ip == 'yourip' ) 
  {

    // Then they can set their site url variable
    $site_url = "http://localhost/your-project-folder/app";

    define('SITE_ROOT', '/path-to-your-root-folder/app');
  
  } else {

    // Then they can set their site url variable
    $site_url = "http://staging-url/app";

    define('SITE_ROOT', '/path-to-staging-root-folder/app');

  }
```