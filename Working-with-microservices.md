# Introduction

The XCoLab has several microservices, which each access their own database tables and expose their objects to clients. Some services provide simple CRUD on the DB, while others provide more advanced functionality (our goal is to move more business logic to the services over time).

# Service communication

The services expose a RESTful API, which is consumed by client libraries. Services can also communicate with other services by using their client libraries. For each X-service module, there is a corresponding X-client module that contains the POJOs as well as client classes, which perform HTTP requests to the services.

# How-tos

## Creating a new entity

In order to create a new entity and expose it to the clients, several steps must be taken.

### In the microservice
1. Create the table in your local database
2. Check your service's pom.xml to make sure the table is included in the jOOQ configuration
3. Run ./mvnw compile to generate jOOQ model classes from the database schema
4. Create DAO for the new entity
5. Create API endpoints to expose desired functionality

### In the client
1. Create POJO
2. Create client class or methods
    * create RestResource for the POJO
    * use query language to create methods that consume certain endpoints

## Adding a field to an existing entity

If you add a new field to an existing entity, it's a bit easier.

Note: You can also optionally extend the DAO, controller and client to allow searching by the new field. 

### In the microservice
1. Create the field in your local database
2. Run ./mvnw compile to update the jOOQ model classes
3. Edit the DAO to include the new field (update, create)

### In the client
1. Add new field to POJO

## Database changes

To make sure your database changes are executed in our CI builds and on our productions servers, make sure you modify the xcolab-schema.sql file accordingly and include a migration script in sql/deployments

