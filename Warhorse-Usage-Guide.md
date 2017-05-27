# Warhorse Usage Guide

## The Command-line Interface (CLI)

### Executing tasks

Warhorse is designed to be used as a command-line tool.

    warhorse <command> <...options>

It offers a fixed, but configurable, set of available commands to the developer:-

#### build 
A development build - just precompile templates and bundle code.
#### create 
Creates a new Warhorse project in a sub-directory below the current directory.
#### distribute
A full production build - runs tests, runs linters, writes docs, packs assets and bundles code.
#### document
Writes full documentation: API, test, coverage, lint reports.
#### lint
Runs the various linters across the project source.
#### fix
Fixes 'auto-fixable' linting issues throughout the project source.,
#### pack
Packs all static assets and moves them into place in the final distribution.
#### publish
Publishes the distribution, updating versions and tagging.
#### run
Runs a custom user-defined task script.
#### test
Runs the unit tests and tests unit coverage.
#### watch
Actives the project watcher (and optionally, a linked development server). 

For example, tells Warhorse to test, build, document and bundle your project with a custom config:-

    warhorse create module
    
But if you want to run, for example, just the tests in a project that uses Warhorse Conventions, simply:-

    warhorse test

Additionally, there is option to add user-defined tasks.  Although, if Warhorse is doing it's job well - this functionality should rarely be required.

    warhorse run my-task

### Configuring tasks

Warhorse has a single configuration script.  After a standard install, it can be found in the project's ./bin/ directory:

    _warhorse.js

In this file is the skeleton of Warhorse's configuration - which can be modified to suit your needs - or left, as is, if you require nothing special.

For example, the build task looks like this:

```javascript
warhorse.task("build", function() {
    warhorse.load("./src/js/**/*.js", function(file) {
        warhorse.bundle(file, function(file) {
            warhorse.save(file, "./dist/js/");
        });    
    });
});
```

If you wished to change Warhorse bundling default - and NOT use minification - then you can add a config to the bundle call like:-

```javascript
warhorse.task("build", function() {
    warhorse.load("./src/js/**/*.js", function(file) {
        warhorse.bundle(file, function(file) {
            warhorse.save(file, "./dist/js/");
        },{
            minify: false
        });    
    });
});
```