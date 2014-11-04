#Bower

## What is bower 
[Bower](http://bower.io/) works by fetching and installing packages from all over, taking care of hunting, finding, downloading, and saving the stuff you’re looking for. Bower keeps track of these packages in a file called bower.json. 

## How we use it
We use it to include our javascript libraries, _jQuery_ and _Modernizer_. You can use it however you like but these are recommended for Bread and Butter.

We have a grunt task that concatinates the relevent .js files in these libaries to one file called vendor.js held within the src/js folder. We then minify this and place it in the app/js folder.

## Bower setup

### First time ever steps

You will have to install _Node.js_ and _Node package manager_ on your machine if you have not already.

Node - http://nodejs.org/  
Node Package Manager - https://www.npmjs.org/  

Then make sure you have installed bower globally

`$ npm install -g bower`

### Project setup steps

1. Initialise bower within your project folder  
`$ bower init`
1. Answer all the questions that will be asked in the terminal. Bower will then create a bower.json file in you project folder.
1. Install your packages. Lets start with _jQuery_ and _Modernizer_  
`$ bower install jquery --save-dev`  
`$ bower install modernizer --save-dev`
1. Run grunt  
`$ grunt`

### Joining an already setup project

1. Navigate to your project folder and run  
`$ bower install`  
This will install all the project dependencies
