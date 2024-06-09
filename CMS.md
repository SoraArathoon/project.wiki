# What is CMS?

A **CMS**, or **Content Management System**, is a software application that allows users to create, manage, and modify content on a website without needing specialized technical knowledge. It provides a user-friendly interface to handle the various aspects of web content management, including content creation, storage, and publishing. Here are the key components and features of a CMS:

## Key Components of a CMS

1. **Content Creation**: Tools to create and edit content, such as text, images, videos, and documents.
2. **Content Storage**: A repository where all the content is stored, usually in a database.
3. **Content Management**: Functions to organize, categorize, and manage content, including version control and workflow management.
4. **Publishing**: Tools to publish content to a website or other digital platforms.
5. **Presentation**: Templates and themes to control how content is displayed to users.

## Popular CMS

There are several popular CMS options available, each with its own strengths and weaknesses. The most commonly used CMS systems are:

1. **WordPress**
   - **Advantages**:
     - User-friendly and easy to install.
     - Large number of themes and plugins available.
     - Strong community support.
   - **Disadvantages**:
     - Security issues due to popularity.
     - Can become slow with many plugins and heavy themes.
   
2. **Drupal**
   - **Advantages**:
     - Highly flexible and scalable.
     - Strong security.
     - Suitable for complex and large websites.
   - **Disadvantages**:
     - Steeper learning curve.
     - Fewer themes and plugins compared to WordPress.
   
3. **Joomla**
   - **Advantages**:
     - Flexible and extensible.
     - Good support for multilingual sites.
   - **Disadvantages**:
     - Less user-friendly than WordPress.
     - Fewer developers and community support.

- **Sources**
  - [Best CMS](https://www.techradar.com/best/cms)
  - [7 Best Content Management Software (CMS) Systems Of 2024](https://www.forbes.com/advisor/business/software/best-content-management-software/)

## Why did I choose Wordpress over Drupal?
### User-Friendliness
WordPress is renowned for its ease of use, making it an excellent choice for beginners and non-technical users. Its intuitive interface allows users to create and manage content with minimal effort. The installation process is straightforward, and there are countless tutorials and resources available to help new users get started.

### Themes and Plugins
WordPress offers a vast array of themes and plugins, enabling users to customize the appearance and functionality of their websites without needing to write code. This extensive library makes it easy to add features such as contact forms, SEO optimization, e-commerce capabilities, and more.

### Community and Support
WordPress has a large and active community, providing extensive support through forums, documentation, and third-party websites. This community-driven approach ensures that users can find solutions to their problems quickly and benefit from continuous improvements and updates.

### Cost-Effectiveness
For small to medium-sized websites, WordPress can be a cost-effective solution. Many themes and plugins are available for free, and premium options are generally affordable. This makes WordPress accessible to individuals and small businesses with limited budgets.

### SEO Friendliness
WordPress is designed with search engine optimization (SEO) in mind. Its clean code and the availability of SEO plugins, like Yoast SEO, help users optimize their content for better search engine rankings. This is crucial for increasing visibility and driving traffic to the website.

- **Sources**
  - [Drupal vs Wordpress](https://www.forbes.com/advisor/business/software/drupal-vs-wordpress/)
  - [Drupal vs WordPress – Which CMS Platform is Better For You?](https://www.hostinger.com/tutorials/drupal-vs-wordpress)

## How to use Docker Compose
Explained in more detail in my Docker page. But here is a 9min youtube video that explains this.
[Learn Docker-Compose with WordPress](https://www.youtube.com/watch?v=exmBvjlZr7U) 

# Installation of WordPress

1. Make a visual studio project, file with name "Docker-compose.yml", copy paste 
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
2. Open new terminal
- Type```docker compose up```

3. Run the container
![image](https://github.com/SoraArathoon/project/assets/147560504/18d3138f-356e-44e4-b654-767d003f797a)
![image](https://github.com/SoraArathoon/project/assets/147560504/83136a09-dcbc-41e4-b75f-29531f7760b4)

4. Choose English
![image](https://github.com/SoraArathoon/project/assets/147560504/f1c0e7d9-821b-4fb0-a619-f8f996003398)
![image](https://github.com/SoraArathoon/project/assets/147560504/1df43c9a-a186-441b-b33c-c1131602e40e)
![image](https://github.com/SoraArathoon/project/assets/147560504/ccae81fc-2b08-4e4c-bfea-e72daeb1df46)

5. Log in
![image](https://github.com/SoraArathoon/project/assets/147560504/d17ed4bd-1b7c-4eaf-a67b-5f27bb5dcfaa)

6. Click on Pages
![image](https://github.com/SoraArathoon/project/assets/147560504/d7243b5b-ac86-4cb6-88ed-f74459b8260f)

7. Click on add new page
![image](https://github.com/SoraArathoon/project/assets/147560504/76f393fa-7cbb-4892-88df-25601b117054)
![image](https://github.com/SoraArathoon/project/assets/147560504/70abd70e-b55f-466d-b410-173d5e6261b3)
![image](https://github.com/SoraArathoon/project/assets/147560504/50d475b9-7a81-49e1-9207-c7faccdab0ed)




