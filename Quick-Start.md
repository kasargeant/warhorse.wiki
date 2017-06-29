## Creating a New Module Project

After installation, change directory to where you would like your new JavaScript project set up.  And enter:

    warhorse create module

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

npm WARN untitled@0.0.0 No repository field.
```

Warhorse will have setup up your project structure for a standard NPM module - together will all boilerplate and scripting - in a directory directly below your current location.  If you list the contents of the new directory, you'll see something like:

```
_warhorse.js 
conf/         
dist/         
docs/         
node_modules/ 
src/          
test/
.gitignore
.npmignore
LICENSE
package.json 
```

Move into the directory to try out it's functionality.  And let's start - by doing everything - in one go!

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

## Use in an Existing Project

To use Warhorse to automate your project, you have two options.

The first and actually easiest is simply to rearrange your project's directory structure into one that Warhorse recognises and Warhorse will pick it up from there.

The second option is to make a **_warhorse.js** file placed at the top-level ('root') of your project.  This file can tell Warhorse how it should respond when you give it its various commands - like 'build'.  It details the specific tasks (pipelines of actions), locations and other configurations that Warhorse will use.

A good example of a full task list is: [_warhorse.js](https://github.com/kasargeant/warhorse/blob/master/_warhorse.js)

And extra detail about what each task's options provide - plus, of course, all the tasks available can be found in Warhorse's [API Documentation](https://kasargeant.github.io/warhorse/api/index.html).