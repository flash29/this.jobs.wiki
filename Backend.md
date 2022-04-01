# Backend

### main.go
`main.go` is the entry point to start the server and is present in package `main`. All the http configuration needed for accepting incoming request and forwarding it to the handler methods is done in main.go. Database connection is also initialized when main.go is run. 

### controllers
In controllers package, the handler methods that serve the request are present. \
`feed-controller.go` file has the handler methods for creating posts, adding comments and updating likes of user posts. \
`UserProfileController.go` has the handler methods to update bio, education details, jobs and projects of users. \
`login-controller.go` and `user-controller.go` has the methods to login and register the users respectively. \
`jobposts-controller.go` contains the methods to create, update, retrieve and apply to the jobs by recruiters and users.

All the controller files have a corresponding `*-test.go` files and contain the test cases for all create and update methods.
### models
In models package, model structures for `User, UserPosts, Comment, Like, JobPost` ans `JobApplication` are currently defined. These structs relate to the database table when GORM configuration is included in them. 

### utils
utils package deals with initializing database connection, creating required tables, and auto migrating the models.