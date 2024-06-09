A **NoSQL database** is a type of database that does not use the traditional relational database management principles. Instead, it offers a more flexible and scalable way to store and manage data. NoSQL databases are designed to handle large volumes of data, high speed, and scalability.

### This video explains the history to the mechanism of MongoDB...[MongoDB in 100 Seconds](https://youtube.com/watch?v=-bt_y4Loofg)

# Setting Up and Managing a MongoDB Database via Docker Compose
This guide will walk you through setting up and managing a MongoDB database using Docker Compose.

## Step 1: Install Docker and Docker Compose
Before you start, ensure Docker and Docker Compose are installed on your machine. This part is explained in the Docker page.

MongoDB is a popular document-orientated database server. Unlike a relational database like MariaDB it does not require a strict structure for your data. This form of storing data is what is called NoSQL.

Docker is a great solution for self-hosting your MongoDB server. It makes the setup process straightforward and allows you to run the version you require without fighting with your operating system.

We will be using Docker Compose to set up this server, which allows you to easily run your MongoDB server alongside the software that requires it.

## Step 2: Create a Directory for MongoDB Compose File
Inside your directory where you store Docker compose files, create a new directory for MongoDB (if you prefer)
```
mkdir mongodb
cd mongodb
```
## Step 3: Create and edit the Docker Compose file
Use a text editor like Notepad or VSCode to create a compose.yaml file in the directory.

Add the following content to the file.

```
version: '3.8'

services:
  mongodb:
    image: mongo:latest
    container_name: mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:

```
Save the file as compose.yaml in the mongodb directory.
This configuration sets up a MongoDB service with the latest MongoDB image. It exposes port 27017 on the host and uses a named volume mongo-data to persist data.

## Step 4: Start the MongoDB Service
Run the following command to start the MongoDB service defined in your docker-compose.yml file: 
```
docker-compose up -d
```
This command will download the MongoDB image if it is not already available and start the MongoDB container in detached mode.

## Step 5: Verify MongoDB is Running
In the terminal, list the running containers to verify that MongoDB is running:
```
docker ps
```
You should see a container named mongodb in the list.

![image](https://github.com/SoraArathoon/project/assets/147560504/0737581a-f2c8-4860-8c5c-e1d198efbe5b)

Step 6: Access the MongoDB Shell
To access the MongoDB shell, run the following command:
```
docker exec -it mongodb mongo
```
This command opens an interactive terminal to the MongoDB container and starts the MongoDB shell.




