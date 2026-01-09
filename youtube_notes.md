"#Youtube Notes" 
- We use "appwrite" to have it handle our backend tasks 

React.js
- A javascript library that is maintained by an open source community. Used to simplify your backend workflow by running react on the server
- Hailed the backbone of key stacks like MERN & PERN 
- React uses js and the virtual DOM; that's why you do not see loading...react creates a very dynamic page
    * The Virtual DOM is like a simplified map of your webpage...a js object that mirrors the real DOM
    *This is revolutionary because when something changes, react creates a new virtual DOM element and compares it to the old. Then, only the changed part of the real DOM is updated, making react very fast.

NPM (Node Project Manager)
- Saves you time by giving you access to it's library (packages) to help you build more efficiently. 

React Syntax and Code
- Before creating a react project, you need node.js installed
    * node.js is a js runtime that allows you to run javascript outside of a browser


Vite
- An OS backend for your react a pp 
- An excellent choice for setting up a react app in comparison to "Create React App"
- Using Vite we can create a new react course using a single command making everythingmore efficient. 

Vite React Download files rundown
- vite.config.js
    Allows you to customize the building process by installing plugins, config server settings etc. 
- README.md
    Contains info about the project, like how to run it and what the project does. 
- package.json
    Contains the meta data of the project, such as the name, scripts, and the dependencies needed to run it. 
        dev scipt - starts the dev server 
        build script - creates the production build 
    you can run these commands by inputting "npm run" in the terminal and then the name of the command you want to run.
        before you do that you must install the neccessary dependencies (packages) to run the application using "npm install" / "npm i"
    Steps on how to run your own server:
        Open project folder
        Input "npm install" to run the neccessary packages
        Then run "npm run dev"
        Then click on the URL to start up the local host.
- package-lock.json
    This file is randomly generated whenever you run "npm install" 
        it locks down on the version(s) of your dependencies installed in your project.
            this ensures that everyone has the same dependency versions so that everything can be ran smoothly
- index.html
    this is our main HTML file that your app is loaded, w/ a basic structure 
        example: the root div
            react will infuse with your entire application, vite uses this as the entry point
            + script
            the script points to the main.jsx file which intializes your application. 
- eslint.config.js
    a configuration file used to define the rules and settings for Eslint
        Eslint is a popular "linting" tool that is used to help debug code
- gitignore
    communicates to git which files and folders to ignore whenever commmiting your code
        the MOST important thing to ignore is the "node_modules", you never want to push these through github 
            if they want to then they can just run "npm i"
        the SECOND most important thing to ignore is the ".env file" 
            keeps your environmental variables which need to be kept safe
- node_modules
    contains all the dependencies needed for your project and it is HUGE.
        basically, it contains everything for your app to work and is 100% managed by npm 
- public 
    contains static assests, such as images, icons, and files that don't need to go through Vite's bundler.
        files in here can be referenced directly through their path
- src (Source folder)
    this is where your react components and JS logic go. 
        Tailwind CSS will be applied here through the styles you import into your components. 
    App.jsx
        is where the main UI of your app is defined. 
            whatever you write here will appear on your website.
    main.jsx
        is the entry point of your React app, where React is rendered into the DOM
            in here is where we import our main style file --> index.css, beacuse this is our "entire app".
                index.css contains the global styles of your application. 
    assets
        contains media assests (pictures or icons), and these can be imported into your react components or used within App.jsx by importing them in App.jsx and then using them as the source within the image component
    App.css
        is the styling file specifically for the 
        App.jsx
            you can create as many CSS files as you want and import them to individual/different components, just t omake sure our styles are tidy and separated. 

Components in React
- class based components
    the syntax used to output a simple H2
     class ClassComponent extends React.component { render() {
        return <h2>Class Component</h2>
         }
     }
- 

