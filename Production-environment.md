# Building project
To build the project for production, the following command has to be executed for each service:
```bash
./mvnw package -Pprod jib:dockerBuild
```

# Environment variables
The application requires some confidential data that needs to be set:
* `GOOGLE_API_KEY` - key for accessing the Google API
* `EDEN_API_KEY` - key for collecting the data for Eden, through the ICarol API
* `UWBA_API_KEY` - key for collecting the data for UWBA, through the ICarol API
* `FEEDBACK_RECEIVER_ADDRESS` - the email address used to receive feedback, defaults to feedback@benetech.org
* `SENDGRID_API_KEY` - Sendgrid API key

The easiest way to set them on the Docker enviroment is to add them to other existing vars in the ServiceNetGateway/src/main/docker/app.yml file. 

# Deploying on server
As the app is available to be run on the Docker, the following command will compose all required containers (PostgreSQL, MongoDB, Consul, Consul config loader, ServiceNet and ServiceNetGateway), has to be executed:
```bash
docker-compose -f ServiceNetGateway/src/main/docker/app.yml up -d
```

