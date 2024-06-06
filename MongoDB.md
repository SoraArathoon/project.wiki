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

Add the following content to the file, replacing <ADMINUSER> and <ADMINPASSWORD> with your desired admin username and password:

```
version: '3.8'
services:
  mongodb:
    image: mongo
    container_name: mongodb
    restart: always
    ports:
      - '27017:27017'
    environment:
      MONGO_INITDB_ROOT_USERNAME: <ADMINUSER>
      MONGO_INITDB_ROOT_PASSWORD: <ADMINPASSWORD>
    volumes:
      - ./db:/data/db
```
Save the file as compose.yaml in the mongodb directory.

## Step 3: Add your current user to the “docker” group
With Docker installed the next step is to add your current user to the “docker” group using the usermod command

Adding your user to this group allows you to interact with your Docker containers without being the super-user.
(https://pimylifeup.com/mongodb-docker-compose/)

