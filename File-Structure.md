# Frontend

App.js

App.css

index.js


This folder contains all the components used in 

/components<br>
* NavBar<br>
  * NavBar.js
     * This file creates a navigation bar which stays fixed on the top of the application which allows users to access and route to the options - home, connections, jobs and settings. It also has a logout function that allows users to logout of their accounts. Further, the navigation bar has a search bar (created in the SearchBar folder) which allows user to perform searches. Navigation bar remains constant in every page that the application can be routed to.
  * NavBar.css
    * Styling for the Navigation bar
* SearchBar <br>
   * SearchBar.js 
      * This file creates the search bar which allows the user to search for anything that they wish to, like - people, jobs etc. The search bar appears on the Navigation Bar in the main page <br>
   * SearchBar.css <br>
      * Styling for SearchBar components <br>
* PostBox <br>
     * PostBox.js
       * This file creates a PostBox which allows a user to create a post with multimedia content - photos, pdfs and links. Further, the mandatory comment and tag fields are a part of the post-box. Tags help users to search for relevant content that they are looking for. Each time a user creates a post, the post gets updated on the user's feed. This component appears on the home page of the application.
     * PostBox.css
        * Styling for the PostBox
  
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