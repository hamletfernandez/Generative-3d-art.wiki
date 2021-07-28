# [Three.js](https://threejs.org/) Documentation 

## Setting up directories 

What I found has worked best so far is to have a dedicated directory for whichever project is using the Three.js library. So far, our modules are localized and our projects have not been deployed in any Gamerjibe environment, therefore isolating Three.js projects into their own directory makes things much easier. 

An example:

three/

|

|

->Project 1/

  |

  -> index.html

  -> main.js

  -> style.css

  -> etc.

## The Vite App
For starting purposes, we use the Vite app to create our own local server to run our three.js applications. The Vite app, for starters, also provides our own index.html, main.js, and style.css files we can work with. To install Vite, you can type the following command in the command prompt. It is recommended to use this command inside your project folder(Ex: inside Project 1). 

`npm init vite@latest`

Following this command, it will prompt you for a `project name`, which can be the same as the name of your current working directory. Next, it may or may not prompt you for the `package name` which we do not need for right now. You can simply re-enter the project name. Lastly, it will confirm your version of javascript, for our research purposes we will be using vanilla js. Here is an example of what this process looks like:


`Hamlets-Air:testProject hamletfernandez$ npm init vite@latest
npx: installed 6 in 3.116s

✔ Project name: … testProject

✔ Package name: … testProject

✔ Select a framework: › vanilla

✔ Select a variant: › vanilla`

This process created a new folder inside your working directory called whatever you named your Project, in this case it would be testProject. This folder will hold all your relevant Vite files that will affect your resulting application. This folder should include a node_modules subdirectory, an index.html, a style.css, and a main.js file among other things. 

The process will also present the following commands. These can be followed as directed.

  `cd testEmpty`
  `npm install`
  `npm run dev`

"cd testEmpty" will take you inside the projct folder created by Vite.

"npm install" will install npm inside the project folder. This should only be done once per machine and per project. 

"npm run dev" will run your Vite application! This establishes a local server, something like `http://localhost:3000/`. Typing this inside your preferred search engine will take you to your application. This command should be run whenever you would like to start up your application, that is, unlike "npm install" you may run this command multiple times over the course of the project's development. 

## The Three.js environment
After creating the Vite application you will notice that the html,css, and javascript files have some code already. For right now, we want to focus on the main.js file. We can also delete whatever was found there already. 

### Installing three
To install three.js you must use javascript's "import" keyword to import the library and its functions. Your first line inside the main.js file could look something like:

`import * as THREE from 'https://cdn.skypack.dev/three@<VERSION>';` 

You will want to substitute "<VERSION>" for the latest three.js version. The above example uses a what's called a "content delivery network" (cdn), and in this case skypack, to wrap three.js in an easy to import package. You can find more on skypack [here](https://www.skypack.dev/) and on using three.js with skypack [here](https://www.skypack.dev/view/three).

## GSAP

## dat.gui

## Resources

Three.Js starting documentation:

https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene

Example tutorial:
Three.js tutorial to get started. The following video will visually explain many of the things stated above, and will grant the user experience with gsap, dat.gui, and the basics of the three.js library. 

https://youtu.be/YK1Sw_hnm58

Vite app

https://vitejs.dev/guide/#scaffolding-your-first-vite-project

First Person Shooter Example

https://threejs.org/examples/games_fps.html

Drawing Canvas Example

https://threejs.org/examples/?q=canva#webgl_materials_texture_canvas






