Welcome to the CSCI-656-Lime-Java wiki!

# 1. Introduction

### 1.1 Purpose

This document provides an architectural overview of the system. Specifically use-case and UML, unified modeling language, diagrams were the chosen tools to describe the architecture. This document also provides the API for the application.

### 1.2 Scope

This software architecture document provides an architectural overview of the CSCI-656-Lime software application. This software application is being developed to further understanding of software architecture. The existing software application Lime was used as a . The scope of this software project is the creation of a basic software architecture, implementation of the determined architecture in java, and deployment utilizing a simple API.

# 2. Use-Case View

In order to develop the software architecture use-case diagrams were used.

[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram1.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram2.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram3.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram4.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram5.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram6.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram7.png]]
[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UseCaseDiagrams/Use-Case%20Diagram8.png]]

# 4. Process View

In order to describe the architecture

[[https://github.com/DonnyBuz/CSCI-656-Lime-Java/blob/main/UML%20Diagram.png]]

# 5. Deployment

### API

GET http://localhost:8085/users/all
GET http://localhost:8085/users/{id}
POST http://localhost:8085/users/{id}
POST http://localhost:8085/users/{id}
PUT http://localhost:8085/users/{id}
DELETE http://localhost:8085/users/{id}
GET http://localhost:8085/users/{id}

# 6. DEMO

1. I run a get command:
GET http://localhost:8085/users/all

Expected output:

2. The, I add a user:
POST http://localhost:8085/users/createadmin


