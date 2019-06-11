## Description

- The UI for this project was built using JavaScript and React Libraries. The project was built on the boilerplate setup using Facebook's [create-react-app](https://github.com/facebook/create-react-app), which was modified to create a website to get recommendations. 
- To achieve multiple pages the [react-router](https://reacttraining.com/react-router/web/guides/quick-start) library was used to specify various routes that the user can follow for different workflows. 
- Styling for the components was built by using [react-bootstrap](https://react-bootstrap.github.io/getting-started/introduction/) and [material-ui](https://material-ui.com) libraries

## Setup

### 1. Install dependencies
In your terminal move to the `ui` folder and run the command 
```bash
npm install
```

### 2. Run the application in dev mode
In the [`constants.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/constants.js) file set the `BACKEND_HOST` address to where your flask application is running <br>
In your terminal move to the `ui` folder and run the command 
```bash
npm start
```
navigate to [http://localhost:3000](http://localhost:3000) on your browser to view the app

### 3. Build the app for production
In your terminal move to the `ui` folder and run the command 
```bash
npm run build
```

This builds the app for production to the `build` folder.<br>
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br>
Your app is ready to be deployed!

## Project structure
### `src`
The src folder contains all the components and the JavaScript scripts for the application. 
- [`index.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/index.js): This is the starting point of the application, which injects the main route defined in the [`components/Routes.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components/Routes.js) file.
- [`components`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components) : This folder contains all the pages that depicts a specific workflow:
    - [`Routes.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components/Routes.js) : This page outlines all the routes listed below that a user can be redirected or linked to 
    - [`WelcomePage.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components/WelcomePage.js) : This is the first page a user visits, from here a user can choose one of two possible routes: 
    - [`RecPage.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components/RecPage.js) : This page allows a user to enter a book they previously read to generate recommendations based on that. The user can also explore the recommendations to see a summary, and if they so choose a link is provided to redirect them to where they can read/buy the book online 
    - [`VirtualLib.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components/VirtualLib.js) : This page allows a user to explore books based on a genre they are currently interested in, much like a library. 
    - [`App.css`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components/App.css) : The main css file that has styling for all the components in all the pages. 
    - [`DemoUsers`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/components/DemoUsers): This folder contains two routes styled on two demo users that can be reached using the link specified in the Routes file: <a href="http://localhost:3000/retUser">Demo1</a> and <a href="http://localhost:3000/retUser2">Demo2</a>
- [`constants.js`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/src/constants.js): This file contains all constant values that are used in the application 

### `public`
This folder contains the [`index.html`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/public/index.html) file generated in a dev build, and also contains the images used in the dev build inside the [`images`](https://github.com/kfrankc/thenextbestbook/blob/master/thenextbestbook/ui/public/images) folder