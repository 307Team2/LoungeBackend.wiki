Here's the basic instructions to start using grunt and write all the styling (sass) you could ever dream of.

## Setup: Grunt
[Grunt](http://gruntjs.com/) is a javascript task runner, you can use it to do things like minification, compilation, unit testing, linting, etc, but we're only using it to compile sass into css right now.

Install grunt and the command line interface globally on your computer and install the dev dependencies (run these from the LoungeWeb directory)
```
npm install -g grunt
npm install -g grunt-cli
npm install --dev
```

In a new terminal window (from the LoungeWeb directory) run grunt watch and keep it running. It will listen for whenever a change has been made to the .scss files and compile them into application.css
```
grunt watch
```