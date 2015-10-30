## local and remote urls
So you can actually see something in your browser you will need to set your site url and site root variable within the includes > functions.php file. 

We have added them within php _if_ statements that rely on your server address. This means you can set different ones for each environment or collaborator on the project. 

If you don't know your server address then navigate to http://localhost/your-project-file/test.php and the browser will reveal all!