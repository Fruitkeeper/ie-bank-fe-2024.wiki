## Introduction

The software we are developping is for bank management. I will allow users to manage their bank accounts through a web application. They will be able to create a bank account, edit their account info (country), track balances, etc.. The software will have a frontend, where the user can interact with the account data trhough a home page when accesing the root URL and a bakcend with an API to access the database.   


## Assumptions and Constrains

### Assumptions

- Availability to Azure as the hosting service and including its services like App Service and PostgreSQL Database
- Flask will be used for the backend 
- Vue.js will be used for the frontent 
- When accesing the homepage it would be used through a web browser
- The development team will hvae the necessary skills with Github workflows, Node.js and Python 
- The business team will the database updated with the right information and in a timely manner


### Constraints

- All the environments must use Azure and its services
- We must use Github workflows and branching strategy
- The project must stay within the budget given by IT
- Used programming languages are Js and Python 
- We must comply with the Data Protection laws and the with online banking EU laws 


## General System Description

### System Context

There are 4 components: 
- Frontend: Handles user interactions and displays the bank account management interface.
- Backend: Handles business logic and interacts sith the database. 
- Database: Stores the user data, bank accounts and transactions.
- Infrasturcture: Handles Cloud ressources and the deployment on Azure.

### Infrastructure Architecture design 




TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview

### Environments design 

- Local development environment: this is where we will implement, debug and test our apllication on our local machine. It is composed of the fronted (running vue.js), the backend (Flask API running), the databse (SQLite, lightweight database) and VScode. 
- Cloude development environment: we test the app in near production environment. We can catch the deployment issues early before actual release. It is composed of the frontend (Azure App Service), the backend (Flask API running), the database (Azure PostgreSQL) and the CI/CD Pipeline (automatically deploy code to this env). 
- User acceptance test environment: this is where the client and end-users do the final test of the app before deployed into production. It is as close to the actual poduct we are going to launch. It is composed of frontend, backend, database. 

### Release strategy

We will used GitHub Flow with feature branches fro development and pull request for code review. Code merged into "main" will be automatically deployed into the UAT environment. Development commits will trigger deployment into the Developpement environment. Only after passin through UAT, we will release to production. 

## Functional requirements
1- The system shall display a homepage when users access the root URL (/).  
2- The system shall allow users to create a bank account.  
3- The system shall allow users to input the following details during account creation: Name, Country, Currency and Account balance.  
4- The system shall store the account details in a PostgreSQL database.  
5- The system shall allow users to view a list of their bank accounts.  
6- The system shall validate user inputs, such as ensuring no fields are left empty or fill them with default values.  
7- The system shall provide a REST API for account creation.  
8- The system shall allow users to delete a bank account.  
9- The system shall implement API error handling, including validation errors and database connection issues.  
10- The system shall allow users to update account information.  
11- The system shall log all user actions in the backend for auditing purposes.  
12- The system shall display appropriate messages on account creation success or failure.  
13-The system shall have input validation for the country field, ensuring it accepts only valid country names.  
14- The system shall should display nothing damaging for the IE Bank Corp.   
15- The system shall integrate with Azure Application Insights for monitoring.  
16- The system shall ensure that deployments to UAT use the same configuration as the production environment.  
17- The system shall handle 404 errors and display user-friendly error pages.  
18-The system shall support internationalization for the frontend (future feature).  
19-The system shall encrypt sensitive data such as passwords (future feature).  
20- The system shall handle user authentication and authorization (future feature).  

## Non-functional requirements

### Security


TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
1- The system must perform automated backups of critical data, ideally every 24h and store in diferent geographical locations. 
2- The system must ensure that the maximum allowable data loss during a disaster does not exceed 15 minutes. 
3- The system must be fully recoverable within 1 hour. 

### Availability and reliability




### Recoverability

1- The system must perform automated backups of critical data, ideally every 24h and store in diferent geographical locations.   
2- The system must ensure that the maximum allowable data loss during a disaster does not exceed 15 minutes.   
3- The system must be fully recoverable within 1 hour.   
4- A disaster recovery test must be conducted every 6 months to ensure the system can be restored.   
5- Fault-tolerant database: The system must use fault-tolerant, high-availability database solutions.  


### Business Continuity
1-The system must implement an automatic failover strategy between Azure Availability Zones.  
2- Ideally all critical components of the system must be deployed in a minimum of two Azure regions.   
3- Business-critical functions must be accessible remotely during a disaster, ensuring that employees can continue working, especially so professors get paid and students pay their tuition.   
4- A Business Continuity Plan must be established and updated annually.   
5- In case of a disaster, predefined communication protocols (alerts, emails, etc.) must be triggered to inform relevant stakeholders within 15 minutes.  


### Cost management



### System maintenance and support

1- The system must have 24/7 monitoring to detect anomalies and provide proactive maintenance.  
2- All errors and warnings must be logged in real-time, and notifications should be sent to the support team.  
3- System updates and maintenance must be scheduled during low-traffic periods with prior notice (not like some games who don't warn).  
4- A service level agreement must be in place to ensure that critical issues are resolved within 4 hours, and low-priority issues within 24 hours.  
5- The system must support automatic patching of security vulnerabilities.   


## Software modelling

### Use Case and Sequential model

TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

### Entity relationship diagram

TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram

TODO: Add a data flow diagram that represents the data flow of the system. -->

## Software Quality Assurance (SQA) requirements

### Test plan

TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been developed for the system, including links to each of the tests and to the test results.
