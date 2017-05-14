# Quick Start

### Making a New Project

After installation, change directory to where you would like your new JavaScript project set up.  And enter:

    warhorse init your-project

Warhorse will setup up a project structure, together will all boilerplate and scripting, in a directory immediately below your current location.

    /currentDir/
    /currentDir/your-project

[Note: 'init' conforms to NPM naming standards - so, for example, capital letters cannot be used.]


the two key files used by Warhorse are:-

* ./conf/.warhorserc
* ./warhorse.js

Both can be found in the ./conf/ directory of your new project.

### Use in an Existing Project

To let Warhorse know that you want it to automate your project, two files are required to be added at the top-level of your project directory or in a sub-folder immediately below called conf/ .

The two key files are:-

* ./conf/.warhorserc - A configuration file for the Warhorse application.
* ./warhorse.js - A configuration file for Warhorse's commands and tasks.

And you'll need to edit these to tell Warhorse:-

* Where your source files are found. (Default: ./src/)
* Where your distribution files are put. (Default: ./dist/)
* Where your documentation files are put. (Default: ./docs/)

That's all that's required for setup.

### Executing comands

Warhorse is designed to be used on the command-line, or triggered by file watcher or IDE.

    warhorse <command> <options>

It offers a fixed, but configurable, set of available commands to the developer or CI system:-

* **build**: just pack assets and bundle code.
* **distribute**: runs tests, runs linters, writes docs, packs assets and bundles code.
* **document**: writes full documentation: API, test, coverage, lint reports.
* **lint**: runs the various linters across the project source.
* **lint-fix**: fixes 'auto-fixable' linting issues throughout the project source.,
* **pack**: packs all assets and moves them into place in the final distribution.
* **publish**: publishes the distribution, updating versions and tagging.
* **run**: runs a custom user-defined task script.
* **test**: runs the unit tests and tests unit coverage.
* **watch**: actives a project watcher (and optionally, a linked development server). 

Start perhaps by asking Warhorse to build and test absolutely everything!  
Use:-

    warhorse distribute
    
Then, when you're developing, more likely you'll often just want:-

    warhorse build

### Configuring tasks

Warhorse has a single configuration script.  After a standard install, it can be found in the project's root directory:

    ./_warhorse.js

In this file is the skeleton of Warhorse's configuration - for your project - which can be modified to suit your needs - or left, as is, if you require nothing extra.

For example, the 'precompile-sass' action might look like this:

```javascript
warhorse.task("precompile-sass", function() {
    warhorse.load({})
        .compileSASS({})
        .minifyCSS({})
        .save("./test/data/client_dist/css/" + warhorse.file.name);
});
```

But if you wished to change the defaults - not use minification - and perhaps use instead some custom SASS include path - then you could add a config to the bundle call like:-

```javascript
warhorse.task("precompile-sass", function() {
    warhorse.load({})
        .compileSASS({includePaths: "./some/custom/path/"})
        .save("./test/data/client_dist/css/" + warhorse.file.name);
});
```