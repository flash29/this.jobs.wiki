# Guide 

To set this project and run it. Clone the repo to your local environment using the following command.

`git clone git@github.com:flash29/this.jobs.git`


## FrontEnd

To run the frontend react application you need to have node js installed in your environment.

To check if you already have Node js use the following command in your terminal:
`node -v` and `npm -v`

The -v command results in the version of node or npm installed on your system if you have a version number that means you already have node installed. if you have an error then please install node js from [here](https://nodejs.org/en/).

Once you have node js go to the directory where you cloned this project then use the following commands:

`cd frontend`

This command installs all the packages and sets up create react app `npm install`.

After the installation is complete use the command `npm start`.

To run the unit tests, use the command `npm test`.

To run the cypress tests, use the command `./node_modules/.bin/cypress`

This starts a local server that hosts the react application at localhost:3000.

## Backend

Backend is developed in GoLang ( version 1.17.6) and SQLite3 in-memory relational database is used to persist the data. Gin framework is used for performing http operations and GORM library is used for object relational mapping. 
* ### Pre-requisites
  Golang(preferably 1.17.6) and GCC(for Windows based systems) should be installed. SQLite is included in macOS and Mac OS X by default. It is located in the /usr/bin directory and is called sqlite3. SQLite should be installed on Windows based system

* ### Starting the server
  Navigate to the backend folder in the project setup and run the command `go get .` . This makes sure all the dependancies required are 
  downloaded. Then issue the command `go run main.go` to start the server on port 8080 by default.

  To download the GORM and sqlite driver manually, run the command `go get -u gorm.io/gorm` followed by 
  `go get -u gorm.io/driver/sqlite`