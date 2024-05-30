# Installation of WordPress

Wordpress
make a visual studio project, file with name "Docker-compose.yml", copy paste 
below.

```yml
services:
  # Services line define which Docker images to run. In this case, it will be MySQL server and WordPress image.
  db:
    image: mysql:5.7
    # image: mysql:5.7 indicates the MySQL database container image from Docker Hub used in this installation.
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: MyR00tMySQLPa$$5w0rD
      MYSQL_DATABASE: MyWordPressDatabaseName
      MYSQL_USER: MyWordPressUser
      MYSQL_PASSWORD: Pa$$5w0rD
      # Previous four lines define the main variables needed for the MySQL container to work: database, database username, database user password, and the MySQL root password.
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    restart: always
    # Restart line controls the restart mode, meaning if the container stops running for any reason, it will restart the process immediately.
    ports:
      - "8000:80"
      # The previous line defines the port that the WordPress container will use. After successful installation, the full path will look like this: http://localhost:8000
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: MyWordPressUser
      WORDPRESS_DB_PASSWORD: Pa$$5w0rD
      WORDPRESS_DB_NAME: MyWordPressDatabaseName
# Similar to MySQL image variables, the last four lines define the main variables needed for the WordPress container to work properly with the MySQL container.
    volumes:
      ["./:/var/www/html"]
volumes:
  mysql: {}

```
open new terminal
docker compose up
![image](https://github.com/SoraArathoon/project/assets/147560504/18d3138f-356e-44e4-b654-767d003f797a)

run the container

![image](https://github.com/SoraArathoon/project/assets/147560504/83136a09-dcbc-41e4-b75f-29531f7760b4)
- Choose English,![image](https://github.com/SoraArathoon/project/assets/147560504/f1c0e7d9-821b-4fb0-a619-f8f996003398)
![image](https://github.com/SoraArathoon/project/assets/147560504/1df43c9a-a186-441b-b33c-c1131602e40e)

![image](https://github.com/SoraArathoon/project/assets/147560504/ccae81fc-2b08-4e4c-bfea-e72daeb1df46)

Log in
![image](https://github.com/SoraArathoon/project/assets/147560504/d17ed4bd-1b7c-4eaf-a67b-5f27bb5dcfaa)

Click on Pages


![image](https://github.com/SoraArathoon/project/assets/147560504/d7243b5b-ac86-4cb6-88ed-f74459b8260f)

Click on add new page

![image](https://github.com/SoraArathoon/project/assets/147560504/76f393fa-7cbb-4892-88df-25601b117054)



