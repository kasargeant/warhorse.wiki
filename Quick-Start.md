After installation of Warhorse you can setup your new project in a minute or so.

### Creating a New Module Project

After installation, change directory to where you would like your new JavaScript project set up.  And enter:

    warhorse create

This will start an interactive session with you, like:-
```
kasargeant$ warhorse create
Warning: This directory is missing a _warhorse.js file and is uninitialised.

WARHORSE active.
 COMMAND create
? What name do you want for your project? some-module
? What is the project's purpose or description? A module designed to do something.
? What is the name of the project author? Kyle Alexis Sargeant
? What is the email address for the project? kasargeant@gmail.com
? What version number should this project be set at? 0.0.0
? Which license do you wish to use? GPL-3.0
? Which Warhorse project convention do you wish to use? module
? Which CSS preprocessor do you wish to use? none
? Which testing setup do you wish to use? Jest
? Which template engine do you wish to use? none

npm WARN jest-html-reporter@0.1.0 requires a peer of jest@19.x but none was installed.
npm WARN untitled@0.0.0 No repository field.
```

Warhorse will have setup up your project structure for a standard NPM module - together will all boilerplate and scripting - in a directory directly below your current location.  If you list the contents of the new directory, you'll see something like:

```
_warhorse.js 
conf         
dist         
docs         
node_modules 
src          
test
package.json 
```

Move into the directory to try out it's functionality.  Let's start by doing everything - in one go!

    cd some-module/
    warhorse distribute

This will build, lint, test, document and bundle/package a distribution of the module's default placeholder code in dist/.  And if you check, you'll find a close mirror of src/ - but in a NPM ready publishable format.
 
Now try out some more specific commands with Warhorse:-

    warhorse build
    warhorse lint
    warhorse test

and of course, there's always:-

    warhorse --help

Finally, if you want to look into to how Warhorse sets up the automation in your project - you'll find everything in the _warhorse.js file that's also been generated.

Happy coding!

### Use in an Existing Project

To let Warhorse know that you want it to automate your project, one **_warhorse.js** file is required to be at the top-level of your project directory.  This details how Warhorse should respond when you give it various commands - and also, details the specific tasks (pipelines of actions) that Warhorse will use.

A good example of a very simple task list is: [_warhorse.js](https://github.com/kasargeant/warhorse/blob/master/src/conventions/module/_warhorse.js)

A good example of a full task list is: [_warhorse.js](https://github.com/kasargeant/warhorse/blob/master/_warhorse.js)

Additionally, you can (SOON!) also use an optional cross-project setting file located in your home directory called: **.warhorse.json**
