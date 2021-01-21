![Logo](https://cdn.discordapp.com/attachments/760248108495274024/778004613910888458/RevatureWithText.png)
## Getting Started
1. Downloading
2. Starting Locally
3. Starting on AWS

## Downloading
Go to [the main branch of the repository](https://github.com/revaturelabs/client-engagement-portal-back) and click the green 'Code' button and copy the HTTPS link and clone the repo. Downloading from other branches voids any and all warranties.

You will also need to obtain a JSON credentials file for connecting to Firebase for authentication. This file contains sensitive information, so it should be stored on your local machine and <b>NEVER</b> pushed to version control. 

## Starting Locally
Import the project at the root directory containing the pom.xml into an IDE with Spring Tool Suite installed. You will also need [Lombok](https://projectlombok.org/setup/overview) installed in your IDE, because manually writing boilerplate is for nerds. All you should have to do after installing those dependencies is set the environment variables listed below. Once you have completed these steps, go to the Spring Boot dashboard and start the project. It should automagically create the application jar and execute it.

Optionally you can build the project using the following command:
> mvn clean package

and run the JAR file in the target folder. 

## Environment Variables
This application uses the following environment variables for configuration. Make sure they are set properly on your system before starting the project. 

- GOOGLE_APPLICATION_CREDENTIALS (Path to the JSON file containing the necessary credentials for connecting to Firebase<sup id='#f1'>[1](#footnote)</sup>) 
- DB_URL (JDBC URL string for connecting to your database)
- DB_USERNAME (username for authenticating to your database instance)
- DB_PASSWORD (password for authenticating to your database instance)


<sub><a id='footnote'>1</a>. This is the JSON file referenced above that should <b>NOT</b> be pushed to version control.</sub>

The project uses an H2 database by default, so the DB_URL, DB_USERNAME, and DB_PASSWORD environment variable values should be the default for h2. 
- DB_URL: jdbc:h2:mem:testdb
- DB_USERNAME: sa
- DB_PASSWORD: password

Optionally you can run this project with a postgresql database, just be sure to change the driver in the application.properties file and set the environment variables accordingly. 

## Test Credentials
The following credentials are on Firebase for testing purposes. If you are using the default H2 database, the users will already be in the database. If using a postgresql database be sure to run the data.sql file in the resources directory on the database before running the application. 

Admin: 
- username/email- test@test.com 
- password-password

Client: 
- username/email- client@client.com 
- password-password

## Starting on AWS
Check out [This Link](https://github.com/revaturelabs/client-engagement-portal-back/wiki/Jenkins-AWS-Pipeline) to get started!
