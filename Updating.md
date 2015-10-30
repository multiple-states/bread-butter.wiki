#Updating

**We are no longer updating this page. It is too time consuming for the amount of times we are using it.** 

##Updating from v0.10.1 to v0.11.0

This update involves removing bootstrap from Bread and Butter so if you are doing this on an existing project it is likely to be a large task in your project roadmap. Hence it is not useful to document this here. 

##Updating from v0.10.0 to v0.10.1

1. Run the grunt clean task in your current project  
`grunt clean`
1. Pull down the zip folder containing Bread and Butter v0.10.1
1. Merge these files with your current equivalents:  
pages/.htaccess
grunt/bower_concat.js
grunt/watch.js
includes/functions.php
1. Install grunt-newer to your project folder:
`npm install grunt-newer --save-dev`
1. Run grunt:  
`grunt`

##Updating from v0.9.1 to v0.10.0

1. Run the grunt clean task in your current project  
`grunt clean`
1. Pull down the zip folder containing Bread and Butter v0.10.0
1. Note down any project specific grunt setups. You will manually need to include these in the new gruntfile later.
1. Replace these files:  
gruntfile.js  
pages/.htaccess
1. Add this folder and all it's files:  
grunt/
1. Add back any project specific grunt setups if you noted any down in the previous step. They will now go within the separate grunt tasks in the new grunt folder.
1. Install load-grunt-config to your project folder:
`npm install load-grunt-config`
1. Run grunt:  
`grunt`

##Updating from v0.9.0 to v0.9.1

1. Run the grunt clean task  
`$ grunt clean`
1. Check your gruntfile to see what snippets you are using (Lines 38 to 48). Move the php files for those snippets from src>snippets to src>modules. Move the js files for those snippets from src>snippets to src>js. Note the snippets with js files. You will need to add these to your uglify task later on.
1. Check the top of your modules.less file to see if you are including any snippet.less files. If you are then remove the include and copy and paste the actual less code from the snippet.less file into your modules.less file.
1. Delete the src>snippets folder
1. In style.less remove the include reference to the rem-units.less mixin(Around lines 46 to 50). 
1. Go through your all of your less files and replace any of the mixins used in your code. Laborious we know. Sorry.
1. Delete the src/less/mixins folder
1. Remove any dependency libraries from your src/js folder. Note these down as we will add these later using Bower.
1. In your src/includes/footer.php file remove the script links to these dependencies and any others that may be found there (jQuery and jQueryUI possibly). Note those down too. Modernizer may be in your header.php file.
1. Insert the below where your other script includes were:  
`<script type="text/javascript" src="<?php echo $site_url ?>/js/vendor.min.js"></script>`
1. Note down your path template in your current gruntfile.js (Around line 8).
1. Note down any project specific grunt setups. You will manually need to include these in the new gruntfile later.
1. Pull down the zip folder containing Bread and Butter v0.9.1
1. Replace the following files within your root folder:  
gruntfile.js  
.gitignore  
package.json  
1. Add back any project specific grunt setup if you noted any down in the previous step.
1. Add any old snippets with js files (noted previously) to the new uglify grunt task.
1. If you have not already then install Bower globally  
`$ npm install -g bower`
1. Install Bower within your project
`$ bower init`
1. Answer all the questions that will be asked in the terminal. Bower will then create a bower.json file in you project folder.
1. Install your dependencies noted down previously. As a minimum you will need _jQuery_ and _Modernizer_:  
`$ bower install jQuery --save-dev`  
`$ bower install modernizer --save-dev`
1. Update your readme file to reference the new version number of bread and butter where nessessary.
1. Install new grunt dependencies
`$ npm install --save-dev load-grunt-tasks grunt-bower-concat grunt-pixrem grunt-contrib-clean`
1. Run grunt  
`$ grunt`
1. If you have custom fonts run fontload task  
`$ grunt fontload`
1. Remove the app folder from being tracked by git in order to match the new changes within the .gitignore file:  
`$ git rm --cached -r app/`  
1. Commit the removal:  
`$ git commit -m"Stop git tracking the app folder to be inline with the Bread and Butter v0.9.1 workflow."`
1. Commit the update  
`$ git add -A`  
`$ git commit -m"Update Bread and Butter from v0.9.0 to v0.9.1"`