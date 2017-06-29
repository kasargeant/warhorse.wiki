# Warhorse Conventions

## Overview
Warhorse favours "convention over configuration".  Sticking to good conventions - saves a ton of configurational complexity and consequently too, a ton of developer and tester time that would be wasted having to update all the special paths, namings and project layouts throughout the life of a changing project.

This convention-based approach works extremely well for the majority of "real-world" production projects with a typical level of product complexity. 

Additionally, where any fixed standard exists within the JavaScript ecosystem - ideas from other language ecosystems have been adopted - wherever they could enhance code clarity.

For example, I shouldn't have to tell every task runner I have to put together - that my source is in the src/ directory!  Because for the last hundred projects I wrote, it was in the src/ directory - and the number of times in my entire 20+ year programming career where I wrote code that wasn't in a directory called src/ is almost never!!!
 
Thus Warhorse EXPECTS to find your source code and sub-directories under src/ - to save you the burden.  To save you having to type those four letters "src/"... a thousand f*ckin' times in your future!!!

And that's just one benefit. :)

### Project Conventions

#### Layout

Warhorse offers a number of standard project setups "out-the-box":-

* **module** - an server-side (Node) module layout ✅
* **client** - a browser-based client application layout 🚫
* **client-mobile** - a mobile-based application (Cordova/PhoneGap) layout 🚫
* **library** - a client-side library module layout 🚫
* **server** - a server-side (Node) application layout 🚫
* **fullstack** - Full-stack application layout 🚫

In addition, all client-side applications can be pre-configured for either the browser or Cordova/PhoneGap.

#### Structure

The general project structure of each project template aims to be as flat and as simple as is practical.  Additionally, the various template directory layouts easily interchangeable and overlaid.  For example, starting a project using a client layout and then realising that you wanted a full-stack layout is as easy to fix as one Warhorse command and a file cut 'n paste! 

In each project Convention, you will find:-

* all configuration files in: *./conf*
* all documentation and reports in: *./docs*
* all source code in: *./src*
* all tests can be found in: *./test*
* all distribution code outputted to: *./dist*

In addition, the 'source', 'test' and 'distribution' directories - are 'mirrors' of each other in structure - thus making all code/asset organisation uniform and "obvious" to anyone looking at this project for the first time.

The only exception to this simple design being package.json, LICENSE and a few others that - require - to be at the top-level.

## Documentation Conventions

All documentation except the README are automatically generated and updated by Warhorse.  

It provides as standard:-
 
 * API documentation for the projects source code
 * a result report for the project's unit tests
 * a coverage report for the project
 * and lint reports for the various code and CSS resources used.
 
