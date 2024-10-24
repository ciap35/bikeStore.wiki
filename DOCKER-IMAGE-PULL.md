Instructions to Pull and Run MongoDB and BikeStore Application
Prerequisites:


Step 1: Pull the Docker Images
#Open a terminal (or Docker Desktop terminal).

Pull the MongoDB image (if you don't already have it):

`docker pull mongo:latest`

Pull the BikeStore application image from Docker Hub:

`docker pull ciap35/biker-shop:v1.0`

Step 2: Create the Docker Compose File
#In your project directory, create a docker-compose.yml file with the following content:
Take the compose.yml from the root 
![image](https://github.com/user-attachments/assets/81bc0985-7a3b-4e3e-9e57-b0c1beddaede)


Step 3: Start the Containers
In the terminal, navigate to the directory where the docker-compose.yml file is located.

Run the following command to start the services (MongoDB and the BikeStore application):

`docker-compose up -d`

This command will:

Start MongoDB and create a bikeStore database.
Start the BikeStore application after MongoDB is ready.
Step 4: Verify the Containers are Running
Run the following command to check the status of the containers:

`docker-compose ps`
You should see both mongodb and bikestore-app running.

Step 5: Access the Application
Once both containers are up and running, open your web browser and go to:

http://localhost:8080
This will load the BikeStore application connected to MongoDB.

Step 6: Stop the Containers (Optional)
If you want to stop and remove the containers, run the following command:

`docker-compose down`
This will stop and remove both the MongoDB and BikeStore containers, but the data in the mongodb_data volume will be preserved.