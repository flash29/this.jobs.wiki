# Guide 

To set this project and run it. Clone the repo to your local environment using the following command.

`git clone _link of this repo_`


## FrontEnd

To run the frontend react application you need to have node js installed in your environment.

To check if you already have Node js use the following command in your terminal:
`node -v` and `npm -v`

The -v command results in the version of node or npm installed on your system if you have a version number that means you already have node installed. if you have an error then please install node js from [here](https://nodejs.org/en/).

Once you have node js go to the directory where you cloned this project then use the following commands:

`cd frontend`

This command installs all the packages and sets up create react app `npm install`.

After the installation is complete use the command `npm start`.

This starts a local server that hosts the react application at localhost:3000.

## Backend

Backend is coded in GoLang and SQLite3 in-memory database is being used to store the data.
Golang (preferably version 1.17.6) and a GCC complier should be installed in your environment.

Once Golang and GCC are installed, go to `backend` directory and enter the command `go run main.go`
The server should be running on port 8080