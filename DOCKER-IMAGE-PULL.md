# Biker Shop Docker Image Instructions

This guide provides step-by-step instructions for pulling and running the Docker image `ciap35/biker-shop:v1.0` from Docker Hub.

## 1. Pull the Docker Image
To pull the image from Docker Hub, use the following command:

`docker pull ciap35/biker-shop:v1.0`



## 2. Run the Docker Container
After pulling the image, run the container using the command below:


`docker run -d -p 8080:8080 ciap35/biker-shop:v1.0`
-d: Runs the container in detached mode.
-p 8080:8080: Maps port 8080 on the container to port 8080 on your host machine.

## 3. Verify the Container is Running
To check if the container is running, execute:

`docker ps`