# Frontend

App.js

App.css

index.js


This folder contains all the components used in 

/components<br>
   > NavBar<br>
   > SearchBar <br>
  
This folder contains all the contents displayed in when clicked on the navigation bar

/dashboard
  > Home <br>
  > Connections <br>
  > Jobs <br>
  > Settings <br>
 
This folder contains the scripts for login and registration

/login
  > Login <br>
  > Registration <br>

This folder contains all the images and icons used in the application

/images
# Backend
### main.go

Main function, contains Router and DB connection. All the APIs to be exposed are defined here.

### controllers

Business logic is coded in feed-controllers.go

### models
Model structures for Users, UserPosts and Comments are defined.

### utils
SQLite3 DB connectivity and migration steps.