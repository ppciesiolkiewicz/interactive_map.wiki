## Get User - return user found with given Id

GET
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/places/{id}

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places/testId

## Create User - return Id of created user

POST
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/users
Content: UserTO 

example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/places
//TODO add content when API will be added

## Update user - update user with given id

PUT
Consumes application/json
http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/users
Content: UserTO

example:
http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/users
//TODO ADD CONTENT

 