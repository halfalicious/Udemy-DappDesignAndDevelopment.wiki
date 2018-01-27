# Required Tools
* [Metamask](https://metamask.io/) browser extension
* [NodeJS](https://nodejs.org/en/) and the following NodeJS packages: 
  - [Yeoman](http://yeoman.io/)
  - [Yeoman WebApp Generator](https://github.com/yeoman/generator-webapp)
  - [Gulp](https://gulpjs.com/)
  - [Bower](https://bower.io/)

# Tool Installation
1. Install Metamask, create a new account, and log in
2. Install NodeJS
3. Install Yeoman:
`npm install -g yo`
4. Install the Yeoman WebApp Generator:
`npm install -g generator-webapp`
5. Install Gulp:
`npm install -g gulp`
6. Install Bower:
`npm install -g bower`

# Tool Configuration
1. Generate a new webapp template:
`yo webapp`
   - Unselect all additional features
   - Don't include JQuery
2. Replace the following project files with the corresponding files from the repo: 
   - `app\index.html`
   - `app\scripts\main.js`
   - `app\styles\main.css`
3. Launch the app in a browser:
`gulp serve`

### Notes: 
* The app logs debug and error messages to the JS console
* The app was made as a quick exercise to learn Solidity and interacting with the Ethereum blockchain so the UI is very rudimentary