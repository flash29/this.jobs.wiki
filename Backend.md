# Backend

### main.go
`main.go` is the entry point to start the server and is present in package `main`. All the http configuration needed for accepting incoming request and forwarding it to the handler methods is done in main.go. Database connection is also initialized when main.go is run. 

### controllers
In controllers package, the handler methods that serve the request are present. \
`feed-controller.go` file has the handler methods for creating posts, adding comments and updating likes of user posts. \
`UserProfileController.go` has the handler methods to update bio, education details, jobs and projects of users. \
`login-controller.go` and `user-controller.go` has the methods to login and register the users respectively. \
`jobposts-controller.go` contains the methods to create, update, retrieve and apply to the jobs by recruiters and users.\
`connections-controller.go` has methods to handle the user connection requests. These handlers include requesting a connection, accepting, declining connection, retrieving the list of connections, pending connections and finally people you may know handlers.\
`search-controller.go` contains handler methods to process requests related to people and job searches.

All the controller files have a corresponding `*_test.go` files and contain the test cases for all create and update methods.
### middleware
The middleware package contains logic that validates the JWT token and passing the request to the next stage if the token is valid.

### models
In models package, model structures for `User`, `UserPosts`, `UserLogin`, `Comment`, `Like`, `JobPost`, `JobApplication`, `UserToken`, `ConnectionRequest` are currently defined. These structs relate to the database table when GORM configuration is included in them. 

### utils
utils package deals with initializing database connection, creating required tables, and auto migrating the models.