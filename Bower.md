#Bower

## What is Bower
[Bower](http://_Bower_.io/) works by fetching and installing packages from all over, taking care of hunting, finding, downloading, and saving the stuff you're looking for. _Bower_ keeps track of these packages in a file called bower.json. 

## How we use it
We use it to include our javascript libraries, _jQuery_ and _Modernizer_. You can use it however you like but these are recommended for Bread and Butter.

We have a _Grunt_ task that makes use of the bower-concat plugin. This concatinates the relevent .js files in these libaries to one file called vendor.js held within the src/js folder. We then minify this and place it in the app/js folder and include it just before the closing body tag.

The exception to the above is Modernizer. We have excluded this from the bower-concat task so that we can include it in the head tag as recommended in the Modernizer documentation.

As the _Bower_ setup is specific to each project we have not installed it in Bread and Butter, we have just writen the Grunt tasks. To make use of the _Grunt_/_Bower_ setup you must install _Bower_ when you first setup your project. 

## Bower setup

### First time ever steps

You will have to install _Node.js_ and _Node Package Manager_ on your machine if you have not already.

Node - http://nodejs.org/  
Node Package Manager - https://www.npmjs.org/  

Then make sure you have installed _Bower_ globally

`$ npm install -g bower`

### Project setup steps

1. Initialise _Bower_ within your project folder  
`$ bower init`
1. Answer all the questions that will be asked in the terminal. _Bower_ will then create a _Bower_.json file in you project folder.
1. Install your packages. Lets start with _jQuery_ and _Modernizer_  
`$ bower install jquery --save-dev`  
`$ bower install modernizer --save-dev`
1. Run grunt  
`$ grunt`

### Joining an already setup project

1. Navigate to your project folder and run  
`$ bower install`  
This will install all the project dependencies
