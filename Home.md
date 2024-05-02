
Welcome to the simulations wiki!

# Abstract

The integration of Spring Boot backend with React frontend and H2 database via JPA repository forms a cohesive and efficient web application framework.

```mermaid
flowchart LR
 subgraph Front-end SPA WEB
    ReactWeb <-- axios --> APIREST
end
subgraph Back-end Java EE
APIREST <-- {enpoint} --> API-REST
    API-REST <-- @RestController --> SpringBootServer

    SpringBootServer <-- JPA --> Database((H2 Database))
end
    style ReactWeb stroke:#333,stroke-width:1px;
    style APIREST fill:#61dbfb,stroke:#333,stroke-width:1px;
    style API-REST fill:#61dbfb,stroke:#333,stroke-width:1px;
    style SpringBootServer stroke:#333,stroke-width:1px;
    style Database fill:#ffffff,stroke:#000000,stroke-width:1px;
```

# Code iterations

| Code Version | Commit | Project |
| -------------| ------ | ------- |
| GitHub code v0.1   | create Spring Boot project, @Controller, @RestController and a *fake array* of `simulation` objects at @Service | [project v0.1](https://github.com/naddiana/Spring-Boot/tree/main/simulations/src/main/java/com/example/demo) |
| GitHub code v0.2   | @Controller with `populate `method & **H2 db memo** | [project v0.2](https://github.com/naddiana/Spring-Boot/tree/3da99b43ea7ba9a94058a24b833f348d2c6e2d04)|
| GitHub code v0.3   | CRUD operations (Read/Delete) API Rest & Postman | [project v0.3](https://github.com/naddiana/Spring-Boot/tree/128833ce86f8f764d1b9d38898b225bd7a2da6c7)|
| GitHub code v0.4   | All CRUD operations API Rest `simulation` with `@OneToMany` bidirectional `player-user` & **Domains-packages **                                  | [project v0.4](https://github.com/naddiana/Spring-Boot/tree/fa36c939a44c638786514e2a55cf18d92e3d4e0e)|

# Summary

This project is a Spring Boot application created using Maven, with dependencies including Lombok, Java Faker, and Thymeleaf. It features a basic project structure and utilizes Spring Boot 3.2.3 and Thymeleaf 3.1.2 for API REST functionalities. The project includes a simulation class, application configuration files like application.properties, and controllers/services for handling simulations. Templates are provided for web rendering. Screenshots demonstrate both web and API REST endpoints.

This **Spring Boot application** serves as the server backend for a **React web application**. It establishes a communication channel between the frontend and backend, allowing the React web application to interact with the database and perform various operations. The backend utilizes **JPA (Java Persistence API)** repository for seamless interaction with the **H2 database**.

By integrating with React, users can access dynamic content and functionalities provided by the backend, enhancing the overall user experience. The backend handles requests from the React frontend, processes data, and interacts with the database using JPA repository, ensuring data integrity and reliability.

> This architecture fosters a robust and scalable web application ecosystem, where changes in the frontend can be seamlessly accommodated by the backend, thanks to the **decoupled** nature of the frontend and backend components.

Additionally, using JPA repository simplifies database operations, abstracting away low-level details and providing a more intuitive interface for interacting with the database.
