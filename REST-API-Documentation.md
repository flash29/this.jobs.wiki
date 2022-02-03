### Retrieve Feed

URL
`localhost:8080/feed`

Request
Method: `GET`

Response
Possible status: 200, 400

Message format: json

Example

Code: 200 OK

```
{
        "id": "2453", 
        "createdBy": "userid",
        "content": "text here",
        "likes": 234,
        "comments" : null,
        "tag" : "tags",
        "attachments" : "base64 converted string here"
}
```

### Create Post
 URL
`localhost:8080/post`

Request
Method: `POST`

Payload: 
```
{
        "createdBy": "userId",
        "content": "new post",
        "tag" : "send the selected tag",
        "attachments" : "base64 converted string here"
}
```
Response
Possible status: 200, 400

Message format: json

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
URL
`localhost:8080/post/post_id`

Request
Method: `PUT`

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
Response
Possible status: 200, 400

Message format: json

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
URL
`localhost:8080/post/post_id`

Request
Method: `DELETE`

Response
Possible status: 200, 400

Message format: json

Example

Code: 200 OK

```
id #123 deleted
```

### Update Likes
URL
`localhost:8080/updatelikes/post_id/liked`

##### 'liked' is a boolean value
Request
Method: `PUT`

Response
Possible status: 200, 400

Message format: json

Example

Code: 200 OK

```
{
        "message" : "likes updated"
}
```

### Post a Comment
URL
`localhost:8080/postcomment`

Request
Method: `POST`

Payload: 
```
{
        "createdBy": "userId",
        "commentData": "new comment",
        "post_id" : 123
}
```
Response
Possible status: 200, 400

Message format: json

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