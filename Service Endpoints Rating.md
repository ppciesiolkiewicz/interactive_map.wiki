## Description

Rating system allows to rate targets with INTEGER values from 1 to 5 

## Get Rating For Target - returns average value of ratings for given target (Event or Place)

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/rates/target/{id}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/rates/target/testPlaceId

## Get Rate - returns rate with given id

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/rates/{id}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/rates/testRateId

## Delete Rate - deletes rate when id and owner are correct

DELETE

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/rates/{id}/{ownerId}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/rates/testCommentId/1

## Create Rate

POST

Consumes: application/json

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/rates/

Content: RateCreationTO

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/rates/

{"rate" : 1, "ownerId":1, "targetId":"target"}

## Update Rate

PUT

Consumes: application/json

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/rates?ownerId={id}

Content: RateTO

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/rates?ownerId=1

{"id":"stringId", "rate" : 1, "ownerId":1, "targetId":"target"}