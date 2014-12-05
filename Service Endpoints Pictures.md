## Workflow

user send via http POST an a file that will be saved on the disk on server side and publish under url, which will e stored in db. After calling GET on the endpoint user receives PictureTO object that contains image name

### images are avaliable under URL:

{server ip}/images/{image_name}

example:

http://jbossas-interactivemap.rhcloud.com/images/lena.jpg

## Get All Pictures For Target - returns all pictures for given target (Event or Place)

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/pictures/target/{id}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/pictures/target/testPlaceId

## Get Picture - returns picture with given id

GET

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/pictures/{id}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/pictures/testPictureId

## Delete Comment - deletes picture data from DB when id and owner are correct

DELETE

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/picture/{id}/{ownerId}

### example:

http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/comments/testPictureId/1

## Create Picture

POST

Consumes: multipart/form-data

http://[server_ip]:[port]/InteligentMapService-1.0/MapService/v1/pictures?ownerId={ownerId}&targetId={targetId}

Content: a file

### example:

curl -v -include --form uploadedFile=@lena.jpg http://127.0.0.1:8080/InteligentMapService-1.0/MapService/v1/pictures?ownerId=owner&targetId=target
