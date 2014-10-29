## Get All Comments For Target - returns all comment for given target (Event or Place)

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/comments/target/{id}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/comments/target/testPlaceId

## Get Comment - returns comment with given id

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/comments/{id}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/comments/testCommentId

## Delete Comment - deletes comment when id and owner are correct

DELETE

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/comments/{id}/{ownerId}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/comments/testCommentId/1

## Create Comment

POST

Consumes: application/json

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/comments/

Content: CommentTO

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/comments/

{"comment": "najlepszy komentarz", "ownerId": 1, "targetId": "target"}