![Logo](https://cdn.discordapp.com/attachments/760248108495274024/778004613910888458/RevatureWithText.png)
### The src folder contains the **main** and **test** packages.

# Main
This is where the magic happens. The client engagement portal backend is split between 4 packages. They are:
* The Controller Package
* The Model Package
* The Repo Package
* The Service Package

## Resources
This is where our application.properties file is located. The application runs on port 9011 and uses Hibernate with PostgreSQL. The database the program is connected to is engagement. If the reader is part of a future branch, you may have to use a different database. Regardless of your temporal disposition, you will _need_ to use a different database for testing. Please do not accidentally wipe the production database.

# Test
Where we keep our tests and the resources for the unit tests (Shocker, I know). The test is split into X packages. They are:
* PACKAGES GO HERE
* PACKAGES GO HERE