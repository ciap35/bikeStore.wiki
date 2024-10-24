Instructions to Pull and Run MongoDB and BikeStore Application
Prerequisites
Docker and Docker Compose installed.
Internet access to pull the images from Docker Hub.
Step 1: Pull the Docker Images
Open a terminal (or Docker Desktop terminal).

Pull the MongoDB image (if you don't already have it):

bash
Copy code
docker pull mongo:latest
Pull the BikeStore application image from Docker Hub:

bash
Copy code
docker pull ciap35/biker-shop:v1.0
Step 2: Create the Docker Compose File
In your project directory, create a docker-compose.yml file with the following content:

yaml
Copy code
services:
  mongodb:
    image: 'mongo:latest'
    container_name: mongodb
    environment:
      - MONGO_INITDB_DATABASE=bikeStore
      - MONGO_INITDB_ROOT_PASSWORD=secret
      - MONGO_INITDB_ROOT_USERNAME=root
    ports:
      - '27017:27017'
    volumes:
      - mongodb_data:/data/db

  bikestore-app:
    image: 'ciap35/biker-shop:v1.0'  # Remote image from Docker Hub
    container_name: bikestore-app
    ports:
      - '8080:8080'
    environment:
      SPRING_DATA_MONGODB_URI: mongodb://root:secret@mongodb:27017/bikeStore?authSource=admin
    depends_on:
      - mongodb

volumes:
  mongodb_data:
Step 3: Start the Containers
In the terminal, navigate to the directory where the docker-compose.yml file is located.

Run the following command to start the services (MongoDB and the BikeStore application):

bash
Copy code
docker-compose up -d
This command will:

Start MongoDB and create a bikeStore database.
Start the BikeStore application after MongoDB is ready.
Step 4: Verify the Containers are Running
Run the following command to check the status of the containers:

bash
Copy code
docker-compose ps
You should see both mongodb and bikestore-app running.

Step 5: Access the Application
Once both containers are up and running, open your web browser and go to:

arduino
Copy code
http://localhost:8080
This will load the BikeStore application connected to MongoDB.

Step 6: Stop the Containers (Optional)
If you want to stop and remove the containers, run the following command:

bash
Copy code
docker-compose down
This will stop and remove both the MongoDB and BikeStore containers, but the data in the mongodb_data volume will be preserved.