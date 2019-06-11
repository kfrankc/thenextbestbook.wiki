### Description

- The UI for this project was built using JavaScript and React Libraries. The project was built on the boilerplate setup using Facebook's [create-react-app](https://github.com/facebook/create-react-app), which was modified to create a website to get recommendations. 
- To achieve multiple pages the [react-router](https://reacttraining.com/react-router/web/guides/quick-start) library was used to specify various routes that the user can follow for different workflows. 
- Styling for the components was built by using [react-bootstrap](https://react-bootstrap.github.io/getting-started/introduction/) and [material-ui](https://material-ui.com) libraries

### Setup

**1. Install dependencies** <br>
In your terminal move to the **ui** folder and run the command 
```bash
npm install
```

**2. Run the application in dev mode** <br>
In the constant.js file set the BACKEND_HOST address to where your flask application is running <br>
In your terminal move to the **ui** folder and run the command 
```bash
npm start
```
navigate to [http://localhost:3000](http://localhost:3000) on your browser to view the app

**3. Build the app for production** <br>
In your terminal move to the **ui** folder and run the command 
```bash
npm run build
```

This builds the app for production to the `build` folder.<br>
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.<br>
Your app is ready to be deployed!

### Project structure
**1. src** <br>
The src folder contains all the components and the JavaScript scripts for the application. 
<ul>
<li> <i>index.js</i> : This is the starting point of the application, which injects the main route defined in the components/Routes.js file. </li>
<li> <i>components</i> : This folder contains all the pages that depicts a specific workflow:
<ul>
<li> <i>Routes.js</i> : This page outlines all the routes listed below that a user can be redirected or linked to </li>
<li> <i>WelcomePage.js</i> : This is the first page a user visits, from here a user can choose one of two possible routes: 
<ul>
<li> <i>RecPage.js</i> : This page allows a user to enter a book they previously read to generate recommendations based on that. The user can also explore the recommendations to see a summary, and if they so choose a link is provided to redirect them to where they can read/buy the book online </li>
<li> <i>VirtualLib.js</i> : This page allows a user to explore books based on a genre they are currently interested in, much like a library. </li>
</ul>
</li>
<li> <i>App.css</i> : The main css file that has styling for all the components in all the pages. </li>
<li> <I>constants.js</i> : This file contains all constant values that are used in the application </li>
<li> <i>DemoUsers</i> : This folder contains two routes styled on two demo users that can be reached using the link specified in the Routes file: <a href="http://localhost:3000/retUser">Demo1</a> and <a href="http://localhost:3000/retUser2">Demo2</a>
</li>
</ul>
</li>
</ul>
<b>2. public </b> <br>
This folder contains the index.html file generated in a dev build, and also contains the images used in the dev build inside the <I>images</i> folder