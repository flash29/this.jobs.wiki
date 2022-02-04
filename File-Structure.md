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
  
This folder contains all the contents displayed when clicked on the navigation bar

/dashboard
* Home <br>
  * CommentCard
    * CommentCard.js
      * This created a comment-card which is used to display the comments on a particular post.
    * CommentCar.css
      * Styling for the comment-card.
  * PostCard
     * Card.js
       * This component renders the contents of a single post. 
     * Card.css
       * styling the card component
     * PostCard.js
       * Sends data of each and every post to the Card Component which displays the data.
     * PostCard.css
       * Styling for the postcard
  * Home.js
    * This code builds the homepage of the application. It uses the components NavBar (navigation bar), SearchBar (search bar), PostCard and PostBox which were created. From the homepage, the user has access to the navigation bar which contains the options - home, connections, jobs and settings. It also has a postbox that allows users to create posts and whenever a post is created, it gets automatically posted onto the user's feed, which uses the postcard component.

* Connections <br>
  * Connections.js 
    * The connections page to which the user would be routed to when the user clicks on the connections button/link on the navigation bar.
* Jobs <br>
  * Jobs.js
    * The jobs page to which the user would be routed to when the user clicks on the jobs button/link on the navigation bar. 
* Settings <br>
  * Settings.js
    * The Settings page to which the user would be routed to when the user clicks on the settings button/link on the navigation bar.
 
This folder contains the scripts for login and registration

/login
  > Login <br>
  > Registration <br>

This folder contains all the images and icons used in the application

/images