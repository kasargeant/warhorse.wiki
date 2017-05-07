# Warhorse Usage Guide

## The Command-line Interface (CLI)

### Executing tasks

Warhorse is designed to be used on the command-line, or triggered by file watcher or IDE.

    warhorse <command> <options>

It offers a fixed, but configurable, set of available tasks to the developer:-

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

For example, tells Warhorse to test, build, document and bundle your project with a custom config:-

    warhorse distribute --config ./conf/.warhorserc
    
But if you want to run, for example, just the tests in a project that uses Warhorse Conventions, simply:-

    warhorse test

Additionally, there is option to add user-defined tasks.  Although, if Warhorse is doing it's job well - this functionality should rarely be required.

    warhorse run my-task

### Configuring tasks

Warhorse has a single configuration script.  After a standard install, it can be found in the project's ./bin/ directory:

    tasks.js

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