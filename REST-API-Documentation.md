### Register User

URL: `<base_url>/auth/register`

Request Method: `POST`

Payload: 
```
{
        "userName" : "User Name",
        "userEmail" : "useremail@ufl.edu",
        "password": "******"
}
```
Id associated to the user is an auto-incrementing value and is assigned directly in the database. `userName, userEmail` and `password` are required fields to register any user. All other user related details can be updated later in the profile section.
Response:

Possible Response status : `201, 400`

Example: Response status 201
The user has been registered and the response with status 201 shows the newly created user details.

```
{
     "createdAt" : 1646363457
     "following" : null
     "password" : ""
     "picture" : ""
     "updatedAt: 0
     "userId" : 1
     "useremail" : "sai@sia.com"
     "username" : "Sneha Paruchuri"
}
```
### Login

URL: `<base_url>/auth/login`

Request Method: `POST`

Payload: 
```
{
        "useremail" : "useremail@ufl.edu",
        "password": "******"
}
```
Both `useremail` and `password` are required. 
Response:

Possible Response status : `200, 400`

Example:

Response status : `200`
```
{
    "token" : "abc"
}
```
### Retrieve Feed

URL: `<base_url>/feed`

Request Method: `GET`

Possible Response status : `200, 400`

Response format: array of json objects representing list of feed posts. All the posts are sorted by date created in descending order. The feed is first populated with `Job-Recruitment` tagged posts followed by other available posts.

Example

Response status: 200 OK

```
[
 {
        "id": "2453", 
        "createdBy": "userid",
        "content": "text here",
        "likes": 234,
        "comments" : null,
        "tag" : "tags",
        "attachments" : "base64 converted string here"
 }
]
```

### Create Post
 URL: `localhost:8080/post`

Request Method: `POST`

Payload: 
```
{
        "createdBy": "userId",
        "creatorId": int id of creator
        "content": "new post",
        "tag" : "send the selected tag",
        "attachments" : "base64 converted string here"
}
```
Id representing the post is auto assigned and auto incremented in the backend. `creatorId` `createdBy` , `content` and `tag` are mandatory fields to create a new post. `attachments` can be any file which is base64 encoded

Response:

Possible status: `200, 400`

Response format: `json`

Example

Code: 200 OK

```
{
        "id": 24, 
        "createdBy": "userid",
        "content": "text here",
        "likes": 0,
        "comments" : null,
        "tag" : "tags"
        "attachments" : "base64 converted string here"
        "likeBy" : [list of userId's]
}
```

### Update Post
URL: `localhost:8080/post/post_id`

Request Method: `PUT`

Payload: 
```
{
        "createdBy": "userId",
        "content": "update post",
        "tag" : "send the selected tag"
        "attachments" : "base64 converted string here"
        "likeBy" : [list of userId's]
}
```
`createdBy` , `content` and `tag` are mandatory fields to create a new post. `attachments` can be any file which is base64 encoded

Possible Response status: `200, 400`

Response format: `json`

Example

Code: 200 OK

```
{
        "id": 24, 
        "createdBy": "userid",
        "content": "text here",
        "likes": 0,
        "comments" : null,
        "tag" : "tags"
}
```

### Delete Post
URL: `localhost:8080/post/post_id`

Request Method: `DELETE`

Possible Response status: `200, 400`

Response format: `json`

Example

Code: 200 OK

```
id #123 deleted
```

### Update Likes
URL: `localhost:8080/updatelikes/`

Request Method: `PUT`

Payload:
```
{
    "postId":2,
    "user_id":"User1",
    "liked":true
}
```
All the fields are mandatory

Possible Response status: `200, 400`

Response format: `json`

Example

Code: 200 OK

```
{
        "message" : "likes updated"
}
```

Code: 400
```
{
        "error" : "You have already liked the post"
}
```

### Post a Comment
URL: `<base_url>/postcomment`

Request Method: `POST`

Payload: 
```
{
        "createdBy": "userId",
        "commentData": "new comment",
        "post_id" : 123
}
```
All the fields are mandatory

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "commentId": 24, 
        "createdBy": "userid",
        "commentData": "text here",
        "post_id" : 123
}
```

### Get User Profile
URL: `<base_url>/userprofile/:id`

Request Method: `GET`

Possible Response status: `200, 404`

Message format: `json`

Example

Code: 200 OK

```
{
     "createdAt" : 1646363457
     "following" : null
     "password" : ""
     "picture" : ""
     "updatedAt" : 0
     "userId" : 1
     "useremail" : "sai@sia.com"
     "username" : "Sneha Paruchuri"
     "bio" : "Some useful info"
     "education" : null
     "projects" : null
     "jobhistory" : null
}
```
### Update Profile Picture
URL: `<base_url>/updatepic`

Request Method: `PUT`

Payload: 
```
{
        "userId": 1,
        "picture": "base64 string"
}
```
All the fields are mandatory

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "message": "Profile photo uploaded successfully"
}
```

### Update Bio
URL: `<base_url>/updatebio`

Request Method: `PUT`

Payload: 
```
{
        "userId": 1,
        "bio": "some info"
}
```
All the fields are mandatory

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "message": "Successfully updated bio"
}
```
### Add Education Details
URL: `<base_url>/addeducation`

Request Method: `POST`

Payload: 
```
{
        "insName": "UF",
        "timeline": "string format of time",
        "gpa" : "",
        "userId" : 1
}
```

Possible Response status: `201, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "educationId" : 1,
        "insName": "UF",
        "timeline": "string format of time",
        "gpa" : "",
        "userId" : 1
}
```
### Add Job Details
URL: `<base_url>/addjob`

Request Method: `POST`

Payload: 
```
{
        "company" : "company 123",
	"timeline" : "some time123",
	"position" : "second position",
	"userId" : 2
}
```

Possible Response status: `201, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "jobHistoryId" : 1,
        "company" : "company 123",
	"timeline" : "some time123",
	"position" : "second position",
	"userId" : 2
}
```

### Add Project Details
URL: `<base_url>/addproject`

Request Method: `POST`

Payload: 
```
{
        "projName" : "proj sample12",
	"description" : "some desc12",
	"userId" : 2
}
```

Possible Response status: `201, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "projectId" : 1,
        "projName" : "proj sample12",
	"description" : "some desc12",
	"userId" : 2
}
```

### Update Education Details
URL: `<base_url>/updateducation`

Request Method: `PUT`

Payload: 
```
{
        "educationId" : 1,
        "insName": "UF",
        "timeline": "string format of time",
        "gpa" : "",
        "userId" : 1
}
```
educationId and userId are mandatory

Possible Response status: `201, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "educationId" : 1,
        "insName": "UF",
        "timeline": "string format of time",
        "gpa" : "",
        "userId" : 1
}
```

### Update Job Details
URL: `<base_url>/updatjob`

Request Method: `PUT`

Payload: 
```
{
        "jobHistoryId": 1,
	"company" : "company 123",
	"timeline" : "some time123",
	"position" : "second position",
	"userId" : 2
}
```
jobHistoryId and userId are mandatory

Possible Response status: `201, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "jobHistoryId": 1,
	"company" : "company 123",
	"timeline" : "some time123",
	"position" : "second position",
	"userId" : 2
}
```

### Update Project Details
URL: `<base_url>/updateproject`

Request Method: `PUT`

Payload: 
```
{
        "projectId" : 1,
	"projName" : "proj sample12",
	"description" : "some desc12",
	"userId" : 2
}
```
projectId and userId are mandatory

Possible Response status: `201, 400`

Message format: `json`

Example

Code: 200 OK

```
{
        "projectId" : 1,
	"projName" : "proj sample12",
	"description" : "some desc12",
	"userId" : 2
}
```
### Upload Resume
URL: `<base_url>/resumeupload/:id`

Request Method: `POST`

Possible Response status: `200,400,500`

Field name: `file`

Message format: `Content-Type: multipart/form-data`

Example

Code: 200 OK

```
{
      "filepath": "file/1850fe01-e30e-4276-8219-7d0bec483063.pdf"
}
```
### Create a Job posting
URL: `<base_url>/jobpost`

Request Method: `POST`

Payload: 
```
{
       "userId": 1,
       "content":"Backend developer 3",
       "validTill" : 1648767770,
       "jobTitle" : "Backend Developer 3",
       "org" : "abc",
       "location" : "abc",
       "salary" : "123K"
}
```
Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
       "jobId" : 1,
       "userId" : 1,
       "createdAt" : 1648753603,
       "content" : "Backend developer 3",
       "validTill" : 1648767770,
       "jobTitle" : "Backend Developer 3",
       "org" : "abc",
       "location" : "abc",
       "salary" : "123K"
}
```

### Update a Job posting
URL: `<base_url>/jobpost/<job_id>`

Request Method: `POST`

Payload: 
```
{
       "userId": 1,
       "content":"Backend developer",
       "validTill" : 1648767770,
       "jobTitle" : "Backend Developer",
       "org" : "abc",
       "location" : "abc",
       "salary" : "100K"
}
```
Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
       "jobId" : 1,
       "userId" : 1,
       "createdAt" : 1648753603,
       "content" : "Backend developer",
       "validTill" : 1648767770,
       "jobTitle" : "Backend Developer",
       "org" : "abc",
       "location" : "abc",
       "salary" : "100K"
}
```
### Apply to a Job posting
URL: `<base_url>/applyjob`

Request Method: `POST`

Payload: 
```
{
    "userId" : 2,
    "jobId" : 1
}
```
Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
[
    {
       "applicationId": 2,
       "userId": 2,
       "jobId": 2,
       "createdAt": 1648767785,
       "updatedAt": 0
    }
]
```

### Retrieve all job postings
URL: `<base_url>/getalljobposts`

Request Method: `GET`

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
[
    {
        "jobId": 4,
        "userId": 1,
        "content": "Job posting 1",
        "createdAt": 1648753603,
        "updatedAt": 0,
        "appliedUsersList": [],
        "attachments": "",
        "validTill" : 1648767770,
        "jobTitle" : "Backend Developer 3",
        "org" : "abc",
        "location" : "abc",
        "salary" : "123K"
    }
]
```

### Retrieve jobs posted by recruiter
URL: `<base_url>/getjobposts/<user_id>`

Request Method: `GET`

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
[
    {
        "jobId": 4,
        "userId": 1,
        "content": "Job posting 1",
        "createdAt": 1648753603,
        "updatedAt": 0,
        "appliedUsersList":  [
                                 {
                                 "applicationId": 2,
                                 "userId": 2,
                                 "jobId": 2,
                                 "createdAt": 1648767785,
                                 "updatedAt": 0
                                 }
                              ],
        "attachments": "",
        "validTill" : 1648767770,
        "jobTitle" : "Backend Developer 3",
        "org" : "abc",
        "location" : "abc",
        "salary" : "123K"
    }
]
```
### Retrieve My Applications
URL: `<base_url>/getappliedjobs/<user_id>`

Request Method: `GET`

![](./assets/appliedjobs.PNG)


Possible Response status: `200, 404`

Message format: `json`

Example

Code: 200 OK

```
[
    {
        "jobId": 4,
        "userId": 1,
        "content": "Job posting 1",
        "createdAt": 1648753603,
        "updatedAt": 0,
        "appliedUsersList": [],
        "attachments": "",
        "validTill" : 1648767770,
        "jobTitle" : "Backend Developer 3",
        "org" : "abc",
        "location" : "abc",
        "salary" : "123K"
    }
]
```
### Request a Connection
URL: `<base_url>/requestconnection`

Request Method: `POST`

Payload: 
```
{
	"requestedFrom" : 3,
	"requestedTo" : 2
}
```
Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
    "requestId": 9,
    "requestedFrom": 3,
    "requestorName" : "User3",
    "requestedTo": 2,
    "createdAt": 1649625788
}
```

### Accept a Connection
URL: `<base_url>/acceptconnection`

Request Method: `POST`

Payload: 
```
{
	  "requestId" : 9,
	  "requestedTo" : 2 (logged in user)
}
```
Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
    "message:": "Accepted Connection from 3"
}
```

### Retrieve Connection Requests
URL: `<base_url>/connectionrequests/<user_id>`

Request Method: `GET`

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
[
    {
        "requestId": 9,
        "requestedFrom": 3,
        "requestorName": "User1",
        "requestedTo": 2,
        "createdAt": 1649625788
    }
]
```

### Decline a Connection
URL: `<base_url>/declineconnection`

Request Method: `POST`

Payload: 
```
{
	  "requestId" : 9,
	  "requestedTo" : 2 (logged in user)
}
```
Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
{
    "message:": "Declined Connection from 3"
}
```

### Retrieve People You May Know
URL: `<base_url>/peopleyoumayknow/<user_id>`

Request Method: `GET`

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
[
    {
        "userId": 9,
        "userName": "Some Name"
    }
]
```

#### Retrieve Followers
URL: `<base_url>/followers/<user_id>`

Request Method: `GET`

Possible Response status: `200, 400`

Message format: `json`

Example

Code: 200 OK

```
[
    {
        "userId": 9,
        "userName": "Some Name"
    }
]
```
### Search for people with their name, email, bio, education, job history, projects.

URL: `<base_url>/search/people?search=<search_term>`

Request Method: GET

Possible Response status: 200, 400, 500

Message format: json

Example

Code: 200 OK
```
{
        "userId": 1,
        "useremail": "test1@test.com",
        "username": "testusername",
        "bio": "test user bio"
}
```
```Code : 400 Bad request when the search term is not present.```

```Code : 500 Internal server error when the search cannot retrieve results.```


### Search for job posts

URL: `<base_url>/search/jobs?search=<search_term>`

Request Method: GET

Possible Response status: 200, 400, 500

Message format: json

Example
```
Code: 200 OK

{
        "userId": "1",                       // creator id of job post
        "useremail": "test1@test.com",
        "username": "testusername",
        "jobId": 7,
        "content": "Job posting 1",
        "createdAt": 1648858320,
        "validTill": 1648958949,
        "jobtitle": "sde",
        "location": "gnv",
        "org": "meta",
        "salary": "10000"
}
```
```Code : 400 Bad request when the search term is not present.```

```Code : 500 Internal server error when the search cannot retrieve results.```