Welcome to the bikeStore wiki!

This project was made with Java 17, SpringBoot, MongoDB and Docker. It's a simple project to scale and test different features of Mongo and SpringBoot into dockerized environment.

To run this project follow the following steps:
Initialize containers.

1)Open the project and step on the root.

2)Exec in terminal: docker-compose up

3)Check if everything runs without erros.

4)Open Postman and run the first endpoint to ensure if everything works fine.

5)You can connect to the container that contains MongoDB to execute querys. For example.
* Identify the container_id of MongoDB
* Open a terminal and exec: docker exec -it <contenedor_id> bash
* cd /usr/bin
* mongosh -u root -p secret --authenticationDatabase admin
* show dbs
* use bikeStore
* show collections
*  db.bikes.find().pretty()
