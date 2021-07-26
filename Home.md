# [Three.js](https://threejs.org/) Documentation 

## Setup and directory structure 

What I found has worked best so far is to have a dedicated directory for whichever project is using the Three.js library. So far, our modules are localized and our projects have not been deployed in any Gamerjibe environment, therefore isolating Three.js projects into their own directory makes things much easier. 

An example:

three

|

|

->Project 1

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






