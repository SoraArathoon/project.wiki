#Setting Up and Managing a MongoDB Database via Docker Compose
This guide will walk you through setting up and managing a MongoDB database using Docker Compose.

##Step 1: Install Docker and Docker Compose
Before you start, ensure Docker and Docker Compose are installed on your machine. This part is explained in the Docker page.

MongoDB is a popular document-orientated database server. Unlike a relational database like [MariaDB](https://pimylifeup.com/mariadb-docker/), it does not require a strict structure for your data. This form of storing data is what is called [NoSQL](https://en.wikipedia.org/wiki/NoSQL).

Docker is a great solution for self-hosting your MongoDB server. It makes the setup process straightforward and allows you to run the version you require without fighting with your operating system.

We will be using Docker Compose to set up this server, which allows you to easily run your MongoDB server alongside the software that requires it.

Step 2: Create a Directory for MongoDB Compose File

Step 3: Add your current user to the “docker” group
With Docker installed the next step is to add your curr### # ## ### ent user to the “docker” group [using the usermod command](https://pimylifeup.com/usermod-command/).

Adding your user to this group allows you to interact with your Docker containers without being the super-user.
(https://pimylifeup.com/mongodb-docker-compose/)

