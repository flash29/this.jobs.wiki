### Retrieve Feed

URL: `<base_url>/feed`

Request Method: `GET`

Possible Response status : `200, 400`

Response format: array of json objects representing list of feed posts. All the posts are sorted by date created in descending order. The feed is first populated with `Job-Recruitement` tagged posts followed by other available posts.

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
        "content": "new post",
        "tag" : "send the selected tag",
        "attachments" : "base64 converted string here"
}
```
Id representing the post is auto assigned and auto incremented in the backend. `createdBy` , `content` and `tag` are mandatory fields to create a new post. `attachments` can be any file which is base64 encoded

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
URL: `localhost:8080/postcomment`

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