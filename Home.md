## Getting Started
I'm assuming you're using Linux or Mac.
First, create a project folder
```
mkdir project
cd project
```
### Install NVM in project directory 
Follow this link: https://github.com/creationix/nvm
### Install Node using NVM
```
nvm install v0.12.2
```
Make v0.12.2 be the default node you'll be using
```
nvm alias default
```
### Clone from github
```
git clone git@github.com:CSE110-SP15/webapp.git
cd webapp
```
### Install Bower to manage client dependencies
This is install globally with `-g`
```
npm install -g bower
```

### Install dependencies
These are located in package.json and bower.json, respectively.
```
npm install
bower install
```
### Install Gulp for build automation
This makes repetitive task easier.
```
npm install -g gulp
```

### Run the project using Gulp
gulp task are located in `gulpfile.js`
```
gulp serve
```