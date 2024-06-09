# Introduction to Docker
## What is Docker and how it is used



### What is Docker
> Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications. By taking advantage of Docker's methodologies for shipping, testing, and deploying code, you can significantly reduce the delay between writing code and running it in production.(https://docs.docker.com/get-started/overview/)

> Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called containers that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run. (https://aws.amazon.com/docker/)

**Free?**
1. Docker Desktop is free for small businesses (fewer than 250 employees AND less than $10 million in annual revenue), personal use, education, and non-commercial open source projects.
2. Otherwise, it requires a paid subscription for professional use.
3. Paid subscriptions are also required for government entities.
4. The Docker Pro, Team, and Business subscriptions include commercial use of Docker Desktop.

[Learn Docker in 7 Easy Steps - Full Beginner's Tutorial](https://www.youtube.com/watch?v=gAkwW2tuIqE)


### How Docker works
Docker works by providing a standard way to run your code. Docker is an operating system for containers. Similar to how a virtual machine virtualises (removes the need to directly manage) server hardware, containers virtualise the operating system of a server. Docker is installed on each server and provides simple commands you can use to build, start, or stop containers.(https://aws.amazon.com/docker/)

### Why use Docker
Using Docker lets you ship code faster, standardize application operations, seamlessly move code, and save money by improving resource utilization. With Docker, you get a single object that can reliably run anywhere. Docker's simple and straightforward syntax gives you full control. Wide adoption means there's a robust ecosystem of tools and off-the-shelf applications that are ready to use with Docker.

### Docker architecture and important concepts

Docker uses a client-server architecture. The Docker client talks to the Docker daemon, which does the heavy lifting of building, running, and distributing your Docker containers. The Docker client and daemon can run on the same system, or you can connect a Docker client to a remote Docker daemon. The Docker client and daemon communicate using a REST API, over UNIX sockets or a network interface. Another Docker client is Docker Compose, that lets you work with applications consisting of a set of containers.


- Docker Compose: 
  - A tool that allows you to define and manage multi-container Docker applications. With Docker Compose, you use a YAML file to configure your application's services, networks, and volumes, making it easier to set up and run complex applications that require multiple interconnected containers.
  - **Example**
```
version: '3'
services:
  web:
    image: nginx
    ports:
      - "80:80"
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: example
```
  - How it works:
    - Define the services that make up your app in docker-compose.yml so they can be run together in an isolated environment.
    - Run docker-compose up to start the application and docker-compose down to stop it.

- Containers: Run the software in isolated environments.
   - Lightweight, standalone, and executable software packages that include everything needed to run a piece of software, such as code, runtime, system tools, libraries, and settings. They are isolated from each other and the host system, ensuring that applications run reliably regardless of the environment.

- Images: Templates used to create containers.
  - Read-only templates used to create containers. They contain the application and all dependencies needed to run it. Images are built from a set of instructions written in a Dockerfile. Once built, an image can be used to create multiple containers.

- Dockerfile: Scripts to build Docker images.
  - Text file containing a series of instructions on how to build a Docker image. Each instruction in a Dockerfile creates a new layer in the image. Instructions typically include commands to specify the base image, copy files, install dependencies, and set environment variables.
  - **Example**
```
# Use an official Python runtime as a parent image
FROM python:3.8-slim-buster

# Set the working directory in the container
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Make port 80 available to the world outside this container
EXPOSE 80

# Define environment variable
ENV NAME World

# Run app.py when the container launches
CMD ["python", "app.py"]
```
  - Steps
    - Create a Dockerfile in your project directory.
    - Add the instructions for building the image (base image, copying files, installing dependencies, etc.).
    - Build the Docker image using docker build -t your_image_name ..
    - Run the Docker container using docker run -p 4000:80 your_image_name.

- Docker Hub: Repository for sharing and storing Docker images. 
  - Cloud-based repository where Docker users and partners create, test, store, and distribute Docker images. It allows users to share images publicly or keep them private. Docker Hub is often used to find and use images created by others, speeding up the development process by reusing existing solutions.
(https://www.docker.com/resources/what-container/)


## How it came to be

### DotCloud: 
Docker was initially developed by a company called DotCloud, which was founded in 2010 by Solomon Hykes. DotCloud provided Platform-as-a-Service (PaaS) solutions. To efficiently manage and deploy applications, they needed a way to isolate and package applications with all their dependencies.

### Early Technology: 
DotCloud used Linux Containers (LXC), a lightweight virtualization technology that allows multiple isolated Linux systems (containers) to run on a single control host. However, LXC was not user-friendly and lacked a cohesive toolset.

### Creation of Docker: 
In 2013, DotCloud rebranded itself as Docker, Inc., and open-sourced the Docker project. The first version of Docker, released in March 2013, provided a simpler and more powerful way to use containers. Docker abstracted away the complexities of LXC, providing a higher-level interface for building, shipping, and running distributed applications

## Problems that Docker solved 

1. Environment Consistency
  - Problem: Different environments cause "it works on my machine" issues.
  - Solution: Containers ensure applications run consistently across different environments.
2. Dependency Management
  - Problem: Conflicting dependencies between projects.
  - Solution: Isolated containers allow different dependencies to coexist without conflicts.
3. Resource Efficiency
  - Problem: VMs consume significant resources.
  - Solution: Lightweight containers share the host OS kernel, improving resource utilization.
4. Rapid Deployment
  - Problem: Slow and error-prone deployment processes.
  - Solution: Docker images enable fast, consistent deployments across environments.
5. Microservices Architecture
  - Problem: Monolithic applications are hard to scale and maintain.
  - Solution: Docker supports breaking applications into smaller, independent services.
6. CI/CD and DevOps
  - Problem: Manual integration and deployment are error-prone.
  - Solution: Docker automates build, test, and deployment pipelines.
7. Portability
  - Problem: Platform-specific dependencies hinder application mobility.
  - Solution: Docker containers can run anywhere Docker is supported, ensuring portability across systems and cloud providers.
0. For more: (https://en.wikipedia.org/wiki/Docker_(software))


# Installation instructions
- Useful links
  - https://docs.docker.com/desktop/
  - https://dockerwebdev.com/tutorials/install-docker/
  - [How to install Docker on Windows - 2024](https://www.youtube.com/watch?v=ZyBBv1JmnWQ)

### Links to install Docker Desktop
- [Install Docker desktop on Mac](https://docs.docker.com/desktop/install/mac-install/)
- [Install Docker desktop on Windows](https://docs.docker.com/desktop/install/windows-install/)
- [Install Docker desktop on Linux](https://docs.docker.com/desktop/install/linux-install/)

## Prerequisites for Docker Installation on macOS, Windows, and Linux

## macOS

### Supported Versions
- macOS Catalina 10.15 and newer

### Hardware Requirements
- 4 GB RAM minimum
- 64-bit processor with Intel hardware virtualization (Intel VT-x) or AMD-V

### Software Requirements
- Virtualisation enabled in macOS settings

### Required Packages
- Docker Desktop for Mac (includes Docker Engine, Docker CLI, Docker Compose, Docker Content Trust, Kubernetes, and Credential Helper)

## Windows

### Supported Versions
- Windows 10 64-bit: Pro, Enterprise, or Education (Build 16299 or later)
- Windows 11 (all editions)
- Windows Server 2016 and later

### Hardware Requirements
- 4 GB RAM minimum
- 64-bit processor with Second Level Address Translation (SLAT)

### Software Requirements
- Hyper-V and Containers Windows features enabled
- WSL 2 (Windows Subsystem for Linux) recommended

### Required Packages
- Docker Desktop for Windows (includes Docker Engine, Docker CLI, Docker Compose, Docker Content Trust, Kubernetes, and Credential Helper)

## Linux

### Supported Distributions
- Ubuntu (16.04, 18.04, 20.04)
- Debian (Stretch, Buster)
- Fedora (29, 30, 31)
- CentOS (7, 8)
- Other distributions with similar configurations

### Hardware Requirements
- 4 GB RAM minimum
- 64-bit processor

### Software Requirements
- Kernel version 3.10 or higher

### Required Packages
- `apt` or `yum` for installing Docker Engine
- Additional tools like `curl`, `gnupg`, `lsb-release` (depending on the distribution)

## General Steps to Install Docker

### macOS

1. **Download Docker Desktop**
   - Visit the link to install Docker. [Install Docker desktop on Mac](https://docs.docker.com/desktop/install/mac-install/)

2. **Install**
   - Open the downloaded `.dmg` file and drag Docker to the Applications folder.

3. **Run Docker Desktop**
   - Open Docker from the Applications folder.
   - Follow the installation prompts.
    - Click `Accept`
    - Choose recommended/advanced settings
    - Click `Finish`

### Windows

1. **Download Docker Desktop**
   - Visit the link to install Docker. [Install Docker desktop on Windows](https://docs.docker.com/desktop/install/windows-install/)

2. **Install**
   - Run the downloaded executable file.
   - Follow the installation prompts, including enabling WSL 2.

3. **Run Docker Desktop**
   - Open Docker Desktop from the Start menu.
   - Follow the installation prompts.
    - Click `Accept`

### Linux

1. **Set Up Repository**
   - Update your package index and install required packages:
     ```sh
     sudo apt-get update
     sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
     ```

   - Add Docker’s official GPG key:
     ```sh
     curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
     ```

   - Set up the stable repository:
     ```sh
     echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
     ```

2. **Install Docker Engine**
   ```sh
   sudo apt-get update
   sudo apt-get install docker-ce docker-ce-cli containerd.io



![image](https://github.com/SoraArathoon/project/assets/147560504/c3e5332a-b942-49c3-b238-bccdcdfb24c2)

## Basic commands
**Docker run**
  - Creates and runs a new container from an image
  - ```docker container run [OPTIONS] IMAGE [COMMAND] [ARG...]``` or ```docker run```
  - Example
    ```docker run -d -p 80:80 nginx```...This command runs an Nginx container in detached mode and maps port 80 of the host to port 80 of the container.

[More options explained here](https://docs.docker.com/reference/cli/docker/container/run/)

**Docker build**
  - Builds a Docker image from a Dockerfile.
  - ```docker build [OPTIONS] PATH | URL | -```
  - Example:
   ```docker build -t my-image```...This command builds an image with the tag my-image from the Dockerfile in the current directory.

**Docker ps**
  - Lists running containers
  - ```docker ps [options]```
  - Example:
   ```docker ps```...This command displays all currently running containers.

**Docker images**
  - Lists Docker images on the host
  - ```docker images [options] [repository[tag:]]```
  - Example
   ```docker images```...Displays all Docker images available on the host system.

