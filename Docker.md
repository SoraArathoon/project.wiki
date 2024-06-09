# Introduction to Docker:
What is Docker and how it is used.

Most important concepts of Docker, such as Containers, images, Dockerfile and Docker Hub.

### What is Docker
> Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. By taking advantage of Docker's methodologies for shipping, testing, and deploying code, you can significantly reduce the delay between writing code and running it in production.(https://docs.docker.com/get-started/overview/)

> Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called containers that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run. (https://aws.amazon.com/docker/)

### How Docker works
Docker works by providing a standard way to run your code. Docker is an operating system for containers. Similar to how a virtual machine virtualises (removes the need to directly manage) server hardware, containers virtualise the operating system of a server. Docker is installed on each server and provides simple commands you can use to build, start, or stop containers.(https://aws.amazon.com/docker/)

### Why use Docker
Using Docker lets you ship code faster, standardize application operations, seamlessly move code, and save money by improving resource utilization. With Docker, you get a single object that can reliably run anywhere. Docker's simple and straightforward syntax gives you full control. Wide adoption means there's a robust ecosystem of tools and off-the-shelf applications that are ready to use with Docker.

### Docker architecture and important concepts

Docker uses a client-server architecture. The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface. Another Docker client is Docker Compose, that lets you work with applications consisting of a set of containers.


- Docker Compose is a tool that allows you to define and manage multi-container Docker applications. With Docker Compose, you use a YAML file to configure your application's services, networks, and volumes, making it easier to set up and run complex applications that require multiple interconnected containers.

- Containers are lightweight, standalone, and executable software packages that include everything needed to run a piece of software, such as code, runtime, system tools, libraries, and settings. They are isolated from each other and the host system, ensuring that applications run reliably regardless of the environment.

- Images are read-only templates used to create containers. They contain the application and all dependencies needed to run it. Images are built from a set of instructions written in a Dockerfile. Once built, an image can be used to create multiple containers.

- A Dockerfile is a text file containing a series of instructions on how to build a Docker image. Each instruction in a Dockerfile creates a new layer in the image. Instructions typically include commands to specify the base image, copy files, install dependencies, and set environment variables

- Docker Hub is a cloud-based repository where Docker users and partners create, test, store, and distribute Docker images. It allows users to share images publicly or keep them private. Docker Hub is often used to find and use images created by others, speeding up the development process by reusing existing solutions.
(https://www.docker.com/resources/what-container/)

    Installatie-instructies:

    Stapsgewijze instructies voor het installeren van Docker op verschillende besturingssystemen (Windows, macOS, Linux).
    Verwijzing naar bronnen waar je hulp kan vinden als ze problemen ondervinden bij het installatieproces.


![image](https://github.com/SoraArathoon/project/assets/147560504/c3e5332a-b942-49c3-b238-bccdcdfb24c2)

    Basiscommando's:

    Overzicht van enkele basiscommando's voor Docker, zoals: 
    docker run
    docker build
    docker ps
    docker images
    Korte uitleg van de functie van elk commando en hoe het te gebruiken.

    Dockerfile:

    Uitleg over wat een Dockerfile is en hoe het wordt gebruikt om Docker-images aan te maken.
    Voorbeeld Dockerfile met eenvoudige instructies, zoals het bouwen van een image met een eenvoudige webserver. Je mag hiervoor de Dockerfile van het voorbeeldproject gebruiken.

    Docker Compose:

    Introductie tot Docker Compose en hoe het wordt gebruikt om meerdere Docker-containers te beheren.
    Voorbeeld van een eenvoudig docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services. Je mag hiervoor het docker-compose.yml bestand gebruiken van het voorbeeldproject.

Gebruik de correcte formattering voor alle onderdelen: Codeblokken, lijsten, links, screenshots.