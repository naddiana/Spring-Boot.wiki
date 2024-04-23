# Project structure
![structureAddRunnerFillingDB](https://github.com/naddiana/Spring-Boot/assets/116998981/a18a432e-5171-4b83-9b48-87dcb5b07e19)
## Postman to test API Rest

Postman is an [API platform](https://www.postman.com/api-platform/) for building and using APIs. Postman simplifies each step of the API lifecycle and streamlines collaboration so you can create better APIs—faster.

[What is Postman?](https://www.postman.com/product/what-is-postman/)

## Code
### Command Line Runner

**CommandLineRunner** is an interface that has **run() method**. It is used **to execute some code just after the Spring Boot application has started**.

The `main` application should implement this `interface` and override its `run` method. In this run method, we write code like initializing our database with some value or any other logic which should be executed **just after the app starts**.

