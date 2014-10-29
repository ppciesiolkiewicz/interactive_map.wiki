## Get All Events

GET
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events

## Get Event - return first place found with given Id

GET
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/{id}

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events/testId

## Create Place - return Id of created place

POST
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/
Content: EventCreationTO 

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events
{"placeId":"testPlaceId","name":"Super place","description":"place for super people","ownerId":1, "tags":["imba"]}

## Get Filtered Events - returns list of events that match tags

POST
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/filtered
Content: Set of tags ("strings") 

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events
[{"tags":["imba", "super"]}]

## Remove Place - removes place if ownerId and eventId are correct

DELETE
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/{id}/{ownerId}

example:
http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events/testId/1

## Update Place - NOT SUPPORTED YET

PUT
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/events/
Content: EventTO 

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/events
{"id":"testId1111111","placeId":"testPlaceId","name":"Super place","description":"place for super people","ownerId":1, "tags":["imba"]}