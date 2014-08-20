## local and remote urls
Set your local and remote urls in functions.php based on your server IP. You can get you server IP but creating a test.php file with the following:

`<?php  $host = gethostname(); $ip = gethostbyname($host); echo  $ip; ?>`

## htaccess 
Includes a rewrite rule in the .htaccess file that allows for clean urls.