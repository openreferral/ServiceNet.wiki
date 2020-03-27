# Building project
To build the project for production, the following command has to be executed for each service (currently ServiceNet, ServiceNetAuth and ServiceNetGateway):
```bash
./mvnw package -Pprod jib:dockerBuild -DskipTests
```

# Environment variables
The application requires some confidential data that needs to be set:
* `GOOGLE_API_KEY` - key for accessing the Google API
* `EDEN_API_KEY` - key for collecting the data for Eden, through the ICarol API
* `UWBA_API_KEY` - key for collecting the data for UWBA, through the ICarol API
* `FEEDBACK_RECEIVER_ADDRESS` - the email address used to receive feedback, defaults to feedback@benetech.org
* `SENDGRID_API_KEY` - Sendgrid API key

There are some optional variables, allowing the services to connect to external PostgreSQL or MongoDB:
* `SPRING_DATA_MONGODB_URI=mongodb://hostname:port/serviceNet`
* `SPRING_DATASOURCE_URL=jdbc:postgresql://hostname:port/dbname`
* `SPRING_DATASOURCE_USERNAME`
* `SPRING_DATASOURCE_PASSWORD`

If some service is running out of memory, it's worth increasing heap size, for example: `_JAVA_OPTIONS=-Xmx3072m -Xms1536m`. I recommend to increase it for the backend service.

The easiest way to set these variables on the Docker enviroment is to add them to other existing vars (servicenet-app) in the ServiceNetGateway/src/main/docker/app.yml file. 

# Deploying on server
As the app is available to be run on the Docker, the following command will compose all required containers (PostgreSQL, MongoDB, Consul, Consul config loader, ServiceNet, ServiceNetAuth and ServiceNetGateway), has to be executed:
```bash
docker-compose -f ServiceNetGateway/src/main/docker/app.yml up -d
```
If you are using an external PostgreSQL or MongoDB instance, remove the corresponding container from app.yml

