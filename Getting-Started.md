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

## Environment Variables
This application uses the following environment variables for configuration. Make sure they are set properly on your system before starting the project. 

- GOOGLE_APPLICATION_CREDENTIALS (Path to the JSON file containing the necessary credentials for connecting to Firebase<sup id='#f1'>[1](#footnote)</sup>) 
- DB_URL (JDBC URL string for connecting to your database)
- DB_USERNAME (username for authenticating to your database instance)
- DB_PASSWORD (password for authenticating to your database instance)


<sub><a id='footnote'>1</a>. This is the JSON file referenced above that should <b>NOT</b> be pushed to version control.</sub>

## Test Credentials
The following credentials are on Firebase for testing purposes. (These users will need to be added to your database manually)

Admin: 
- username/email- test@test.com 
- password-password

```
insert into admin (email, first_name, last_name) values
('test@test.com', 'Jane', 'Doe')
```

Client: 
- username/email- client@client.com 
- password-password

```
insert into client (company_name, email, phone_number) values
('Google', 'client@client.com', '555-444-3333')
```

## Starting on AWS
Check out [This Link](https://github.com/revaturelabs/client-engagement-portal-back/wiki/Jenkins-AWS-Pipeline) to get started!
