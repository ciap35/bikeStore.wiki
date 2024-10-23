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


# POST
`curl --location 'localhost:8080/api/bikes' \`
`--header 'Content-Type: application/json' \`
`--data '{`
  `"model": "CB500X",`
  `"brand": "Honda",`
  `"price": 7500.99,`
  `"engine": {`
    `"type": "Inline-Twin",`
    `"horsepower": 47,`
    `"displacement": 471.0`
  `}`
`}'`

#PUT
`curl --location --request PUT 'localhost:8080/api/bikes/67196cf933a8e6405428d68a' \`
`--header 'Content-Type: application/json' \`
`--data '{`
  `"model": "CB500X",`
  `"brand": "Honda",`
  `"price": 8500.99,`
  `"engine": {`
    `"type": "Inline-Twin",`
    `"horsepower": 47,`
    `"displacement": 471.0`
  `}`
`}`
`'`

#PATCH
`curl --location --request PATCH 'localhost:8080/api/bikes/67196cf933a8e6405428d68a' \`
`--header 'Content-Type: application/json' \`
`--data '{`
  `"price": 8500.99`
`}`
`'`

# GET ALL
`curl --location 'localhost:8080/api/bikes'`

# GET BY ID
`curl --location 'localhost:8080/api/bikes/67196cf933a8e6405428d68a'`

# DELETE
`curl --location --request DELETE 'localhost:8080/api/bikes/671957c4a08bb6207ee9b7e3'`



