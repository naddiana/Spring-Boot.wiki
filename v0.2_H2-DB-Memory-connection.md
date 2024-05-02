# Create project
![Create project Spring Boot](https://github.com/naddiana/Spring-Boot/assets/116998981/19b15278-fe72-4746-bcc8-2fd9aeefea71)
[create project](https://start.spring.io/)

# Project

* IDE: IntelliJIdea Community 2023.3

![structure2](https://github.com/naddiana/Spring-Boot/assets/116998981/1cbfc782-b400-47db-96a2-16348a767aff)

# Dependencies
**Maven Project** from [ Spring Boot init](https://start.spring.io/)
* [Project Lombok](https://projectlombok.org/)
* [Java Faker](https://github.com/DiUS/java-faker)
* [Spring Boot 3.2.3](https://start.spring.io/)
* [Developer tools](https://docs.spring.io/spring-boot/docs/1.5.16.RELEASE/reference/html/using-boot-devtools.html)
* [Thymeleaf](https://www.thymeleaf.org/)
* [JPA](https://spring.io/projects/spring-data-jpa)
* [H2 database testing](https://www.h2database.com/html/main.html)

[pom.xml](https://github.com/naddiana/Spring-Boot/blob/main/simulations/pom.xml)

# Tech stack
* Spring Boot 3.2.3
* Thymeleaf 3.1.2
* Api Rest
* Postman to test
* H2 DataBase

# Code
## Model
###  simulation java @Entity 
[simulation java @Entity](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/com/example/demo/Simulation.java)

![simulationEntity](https://github.com/naddiana/Spring-Boot/assets/116998981/6806e5a5-591d-4ad2-b030-35241d84e2fb)

# Configuration
### application.properties
[application properties](https://github.com/naddiana/Spring-Boot/blob/master/src/main/resources/application.properties)

![aplicationproperties](https://github.com/naddiana/Spring-Boot/assets/116998981/26ea7e7c-1fe6-4d97-b6fb-fbaf37672272)


* [Embedded Web Servers](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html)
* [Change the HTTP Port](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html#howto-change-the-http-port)
* [Use a Random Unassigned HTTP Port](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html#howto-user-a-random-unassigned-http-port)

## Controller & Service
* [Simulation Rest Controller](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/com/example/demo/SimulationRestController.java)
* [Simulation Service](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/com/example/demo/SimulationService.java)

## Repository
[Simulation CRUD Repository](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/com/example/demo/SimulationRepository.java)

## Templates
* [simulations.html](https://github.com/naddiana/Spring-Boot/blob/master/src/main/resources/templates/simulations.html)

# H2 database
**H2 Database** is an open-source relational database management system (RDBMS) written in Java. It is designed to be fast, lightweight, and embeddable, making it suitable for development, testing, and small to medium-sized applications. H2 Database supports standard SQL syntax and provides features such as transactions, triggers, stored procedures, and more.

One of the notable features of H2 Database is its ability to run in embedded mode, where it can be embedded within Java applications, allowing developers to create self-contained applications with an embedded database. Additionally, H2 Database supports in-memory databases, which are stored entirely in RAM, providing extremely fast read and write operations, albeit with data being volatile and not persisted beyond the lifetime of the application.

**H2 Database is popular among developers for its simplicity, performance, and ease of integration, making it a preferred choice for projects requiring an embedded or lightweight database solution.**

## H2 connection

![H2](https://github.com/naddiana/Spring-Boot/assets/116998981/fd91914e-bc87-418b-8221-b90234cd27c5)

Upon startup, Spring Boot initializes a connection pool using HikariCP, a high-performance JDBC connection pooling library. It logs the addition of a connection named conn0, indicating the successful creation of the connection to the H2 in-memory database.

The URL jdbc:h2:mem:0f74afd0-eefb-4b37-af9f-64249cb2ffa2 specifies the database connection details, including the database type (H2), the in-memory storage (mem), and a unique identifier (0f74afd0-eefb-4b37-af9f-64249cb2ffa2).

Subsequently, Spring Boot confirms the completion of the startup process for the Hikari connection pool, indicating that it's ready to handle database connections.

Additionally, Spring Boot autoconfigures the H2 console, making it available at the '/h2-console' **endpoint**.
![h2Endpoint](https://github.com/naddiana/Spring-Boot/assets/116998981/bace0955-4b9e-4ed8-91db-b42068f760b6)

## Step-by-step open web console

1. **URL**: Navigate to `http://localhost:8083/h2-console`
2. **Select H2 Embedded:** Choose the H2 embedded database option
3. **Driver Class and JDBC URL:** `Use org.h2.Driver` as the driver class and `jdbc:h2:mem:database-connection-unique-id` as the JDBC URL
4. **Username and Password:** Enter `sa` as both the username and no password

![stepByStepH2](https://github.com/naddiana/Spring-Boot/assets/116998981/2e2bffe3-7051-4bd8-bcd2-22d8c8a1a1f3)

### DDL
```
**spring.jpa.hibernate.ddl-auto**

Specifically, the spring.jpa.hibernate.ddl-auto property is used to control how Hibernate generates or updates the database schema.

The available options are create, create-drop, update, validate, and none.
```

## H2 console
![H2Console](https://github.com/naddiana/Spring-Boot/assets/116998981/1b97d97f-2fb0-41f8-be9c-5e27a76250d0)

# Outputs & Running
## Screenshots
### H2 DB
![terminalH2](https://github.com/naddiana/Spring-Boot/assets/116998981/1a84276c-0ceb-4040-9601-8a9ea82aa650)
![H2Console8089](https://github.com/naddiana/Spring-Boot/assets/116998981/4f2bc3c5-bba3-4026-9538-c4172253b4fe)

API rest

First at all, you should **populate** your db table `simulations`:

`http://localhost:8089/api/v1/simulation/populate`

and then, fetch data:

`http://localhost:8089/api/v1/simulation/simulations`

![APIrest8089](https://github.com/naddiana/Spring-Boot/assets/116998981/0925e6de-1a25-4bf2-abb6-9c0aca942863)
