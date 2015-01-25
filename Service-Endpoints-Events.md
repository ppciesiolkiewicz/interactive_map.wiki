## Get All Events

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events

## Get Event - return first event found with given Id

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/{id}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events/testId


## Get Events for Place

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/target/{placeID}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events/target/testId
## Create Event - return Id of created event

POST

Consumes application/json

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/

Content: EventCreationTO 

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events
{"placeId":"testPlaceId","name":"Super event","description":"event for super people","ownerId":1, "tags":["imba"], "date":123456765432}

## Get Filtered Events - returns list of events that match tags

POST

Consumes application/json

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/filtered

Content: Set of tags ("strings") 

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events

[{"tags":["imba", "super"]}]

## Remove Event - removes event if ownerId and eventId are correct

DELETE

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/{id}/{ownerId}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events/testId/1

## Update Event

PUT

Consumes application/json

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events?ownerId={id}

Content: EventTO 

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events?ownerId=1

{"id":"testId1111111","placeId":"testPlaceId","name":"Super event","description":"event for super people","ownerId":1, "tags":["imba"], "date":123456789123}