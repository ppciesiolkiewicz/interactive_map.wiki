# Place Service Endpoints:

## Get All Places

GET
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places

## Get Place - return first place found with given Id

GET
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/{id}

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places/testId

## Create Place - return Id of created place

POST
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/
Content: PlaceCreationTO 

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places
{"coordinates":{"longitude":0.9999,"latitude":0.1},"name":"Super place","description":"place for super people","ownerId":1, "tags":["imba"]}

## Get Filtered Places - returns list of places that match tags

POST
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/filtered
Content: Set of tags ("strings") 

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places
[{"tags":["imba", "super"]}]

## Remove Place - removes place if ownerId and placeId are correct

DELETE
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/{id}/{ownerId}

example:
http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places/testId/1

## Update Place - NOT SUPPORTED YET

PUT
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/
Content: PlaceTO 

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places
{"id":"testId1111111","coordinates":{"longitude":0.9999,"latitude":0.1},"name":"Super place","description":"place for super people","ownerId":1, "tags":["imba"]}