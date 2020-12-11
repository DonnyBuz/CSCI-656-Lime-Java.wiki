Welcome to the CSCI-656-Lime-Java wiki!

# 1. Introduction

### 1.1 Purpose

This document provides an architectural overview of the system. Specifically use-case and UML, unified modeling language, diagrams were the chosen tools to describe the architecture. This document also provides the API for the application.

The Lime application is used to provide a scooter renting service for users. The application also allows one to sign up as a "juicer" in order to be compensated for completing tasks, such as recharging scooters.

### 1.2 Scope

This software architecture document provides an architectural overview of the CSCI-656-Lime software application. The application is being developed to further an understanding of software architecture and is only based conceptually on the existing Lime application. The scope of this software project is the creation of a basic software architecture, implementation of the determined architecture in java, and deployment utilizing a simple API.

# 2. Use-Case View

In order to develop the software architecture use-case diagrams were used. Below are use-case diagrams for eight subsystems.

[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram1.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram2.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram3.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram4.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram5.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram6.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram7.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram8.png]]

# 4. Process View

The architecture has been described using a UML diagram. The classes and methods described in the UML diagram were derived from the use-cases show in the use-case diagrams discussed in section 3.

[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UML%20Diagram.png]]

# 5. Deployment

### Install

The following terminal commands are used to run the application:
mvn package
java -jar target/simple-service-1.0-SNAPSHOT-jar-with-dependencies.jar


### API

**GET http://localhost:8085/users/all**

* Returns all users and info in JSON format

**GET http://localhost:8085/users/{id}**

* Returns specified users info in JSON format

**POST http://localhost:8085/users/createrenter**

**POST http://localhost:8085/users/createjuicer**

**POST http://localhost:8085/users/createadmin**

* User info is provided in JSON format

**PUT http://localhost:8085/users/updateuser/{id}**

* User info is provided in JSON format

**DELETE http://localhost:8085/users/deleteuser/{id}**

* Provided id associate user will be deleted


# 6. DEMO

### 1. I run a get command:

GET http://localhost:8085/users/all

Expected output:

        {

        "status": "failed",

        "data": [],

        "message": "No users exist."

        }

### 2. Then, I add a user:

POST http://localhost:8085/users/createadmin

providing:

        {"email":"MikesEmail@gmail.com","password":"P@5sW0rD","name":"Mike","ssn":"xxx-xxx-xxxx"}

Expected Output:

        {

        "status": "success",

        "data": {"email": "MikesEmail@gmail.com","password": "P@5sW0rD","name": "Mike","ssn": "xxx-xxx-xxxx"},

        "message": "Admin registered."

        }

### 3. Then, I add a second user:

POST http://localhost:8085/users/createrenter

providing:

        {"email":"JimsEmail@gmail.com","password":"123456","name":"Jim","ssn":"123-456-7890"}

Expected Output:

        {

        "status": "success",

        "data": {"email": "JimsEmail@gmail.com","password": "123456","name": "Jim","ssn": "123-456-7890"},

        "message": "Renter registered."

        }

### 4. Then, I add a third user:

POST http://localhost:8085/users/createjuicer

providing:

        {"email":"Barabara@yahoo.com","password":"abcde","name":"Barabara","ssn":"987-654-3210"}

Expected Output:

        {

        "status": "success",

        "data": {"email": "Barabara@yahoo.com","password": "abcde","name": "Barabara","ssn": "987-654-3210"},

        "message": "Juicer registered."

        }

### 5. Next, I send a GET command for all users:

POST http://localhost:8085/users/all

Expected Output:

        {

        "status": "success",

        "data": [

        {"userID": "1000","email": "MikesEmail@gmail.com","password": "xxxxxxxxxx","name": "Mike","birthday": "null","homeAddress": "null","ssn": "xxx-xx-xxxx"},

        {"userID": "1001","email": "JimsEmail@gmail.com","password": "xxxxxxxxxx","name": "Jim","birthday": "null","homeAddress": "null","ssn": "xxx-xx-xxxx"},

        {"userID": "1002","email": "Barabara@yahoo.com","password": "xxxxxxxxxx","name": "Barabara","birthday": "null","homeAddress": "null","ssn": "xxx-xx-xxxx"}

        ],

        "message": "All users fetched."

        }

### 6. Next, I send a GET command for user id 1001:

GET http://localhost:8085/users/1001

Expected Output:

        {

        "status":"success",

        "data":[

        {"userID":"1001","email":"JimsEmail@gmail.com","password":"xxxxxxxxxx","name":"Jim","birthday":"null","homeAddress":"null","ssn":"xxx-xx-xxxx"}

        ],

        "message":"User record has been fetched."

        }

### 7. Next, I send a PUT command to update user id 1001:

PUT http://localhost:8085/users/updateuser/1001

providing:

        {"email":"JIMhasAnewEMAIL@gmail.com","password":"123456","name":"Jim Smith","ssn":"123-456-7890","birthday":"","address":""}

Expected Output:

  {

        "status":"success",

        "data":[

        {"userID":"1001","email":"JIMhasAnewEMAIL@gmail.com","password":"xxxxxxxxxx","name":"Jim Smith","birthday":"","homeAddress":"","ssn":"xxx-xx-xxxx"}

        ],

        "message":"User record has been fetched."

  }

### 8. Next, I send a DELETE command for id 1001:

PUT http://localhost:8085/users/deleteuser/1001

Expected Output:

        {

        "status":"success",

        "message":"User record has been deleted."

        }


### 9. Finaly, I send a GET command for all users, and see that id 1001 has been deleted:

GET http://localhost:8085/users/all

Expected Output:

        {

        "status": "success",

        "data": [

        {"userID": "1000","email": "MikesEmail@gmail.com","password": "xxxxxxxxxx","name": "Mike","birthday": "null","homeAddress": "null","ssn": "xxx-xx-xxxx"},

        {"userID": "1002","email": "Barabara@yahoo.com","password": "xxxxxxxxxx","name": "Barabara","birthday": "null","homeAddress": "null","ssn": "xxx-xx-xxxx"}

        ],

        "message": "All users fetched."

        }