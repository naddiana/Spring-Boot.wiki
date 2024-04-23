# Project structure
![structureAddRunnerFillingDB](https://github.com/naddiana/Spring-Boot/assets/116998981/a18a432e-5171-4b83-9b48-87dcb5b07e19)
## Postman to test API Rest

Postman is an [API platform](https://www.postman.com/api-platform/) for building and using APIs. Postman simplifies each step of the API lifecycle and streamlines collaboration so you can create better APIs—faster.

[What is Postman?](https://www.postman.com/product/what-is-postman/)

## Code
### Command Line Runner

**CommandLineRunner** is an interface that has **run() method**. It is used **to execute some code just after the Spring Boot application has started**.

The `main` application should implement this `interface` and override its `run` method. In this run method, we write code like initializing our database with some value or any other logic which should be executed **just after the app starts**.

```
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;


@Component
public class RunnerFillingDB implements ApplicationRunner {
    @Autowired
    SimulationService simulationService;
    @Override
    public void run(ApplicationArguments args) throws Exception {

        simulationService.populate();


    }
}
```
## Rest Controller (delete)
![RestController(delete)](https://github.com/naddiana/Spring-Boot/assets/116998981/7d41dfe7-0aef-4013-99a3-52fa56e608e3)

```
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import java.util.Optional;

@RestController
@RequestMapping("/api/v1/simulation/")
public class SimulationRestController {

    @Autowired
    SimulationService simulationService;

    @Autowired
    SimulationRepository simulationRepository;

    @RequestMapping("/simulations")
    public Iterable<Simulation> getAllSimulations (){


        return simulationService.getAllSimulations();

    }
    @RequestMapping("/populate")
    public String populateDB() {


        simulationService.populate();

        return "ok";
    }
    @DeleteMapping
    public String deleteSimulation(@RequestParam String id) {

        //System.out.println("id:" + id);
        Optional<Simulation> simulationFound = simulationRepository.findById(id);

        //System.out.println("simulationFound:" + simulationFound);

        if (simulationFound.isPresent()){
            simulationRepository.deleteById(id);
            String response = "simulation deleted: " + id;
            return response;
        } else return "id not found";

    }
}
```
## Output
![postmanDelete](https://github.com/naddiana/Spring-Boot/assets/116998981/031b9fe8-4271-4641-89d6-af01b630d8c9)
![H2Console8089](https://github.com/naddiana/Spring-Boot/assets/116998981/101f233e-52bb-4d05-8b76-8c662c8476b7)
![postmanDelete1](https://github.com/naddiana/Spring-Boot/assets/116998981/35dbd566-5003-4822-8705-c067e05c4cf2)
