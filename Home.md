# PLace Service Endpoints:

## Get All Places

GET
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places

## Get Place - return first place found with given Id

GET
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/testId

## Create Place - return Id of created place

POST
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/
Content: PlaceCreationTO 

## Remove Place - removes place if ownerId and placeId are correct

DELETE
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/{id}/{ownerId}

## Update Place - NOT SUPPORTED YET

PUT
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/
Content: PlaceTO 
