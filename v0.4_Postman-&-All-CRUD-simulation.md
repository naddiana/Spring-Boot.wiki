In this version we create the domains and work with RestController. 

    Focus on API Rest and H2 JPA
    Delete web features
    Work on @OneToMany with 2 @Entities
    Define DDD
# Project structure
![structure_model](https://github.com/naddiana/Spring-Boot/assets/116998981/c8b3d21a-401a-40ed-918b-e9d3afb5b0d4)
# POM
[pom.xml](https://github.com/naddiana/Spring-Boot/blob/master/pom.xml)
* new dependencies: JPA and H2

```

<dependency>
	<groupId>com.h2database</groupId>
	<artifactId>h2</artifactId>
	<scope>runtime</scope>
</dependency>
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```
# Model
### JPA @OneToMany bidirectional

![OneToMany](https://github.com/naddiana/Spring-Boot/assets/116998981/a589ce42-541b-45b1-bb83-145da650bd80)

###  Entities

Annotations:

* `@OneToMany`: Establishes one-to-many relationship. Example: `Player` can have multiple `Simulation`. Used in JPA/Hibernate. Annotation: @OneToMany(mappedBy = "Player").`mappedBy`: Indicates the field on the inverse side of a bidirectional relationship. Specifies the field in the owning side that maps the relationship. Example: In a **bidirectional** OneToMany, mappedBy points to the field in the ManyToOne side.
* `@ManyToOne`: Specifies many-to-one relationship. Multiple instances are associated with one instance of another entity. Example: Many `simulation `belong to one `player`.
* `@JoinColumn`: Customizes join column. Example: Specifies foreign key column in @ManyToOne or @OneToOne relationships. Annotation: @JoinColumn(name = "PLAYER_FK").
* `@JsonIgnore:` Excludes field from serialization/deserialization. Example: Hides sensitive or irrelevant data in JSON responses. Annotation: @JsonIgnore.

### Player
![Player](https://github.com/naddiana/Spring-Boot/assets/116998981/2eca5f82-11c6-40a9-8c4c-df625b093d3e)
![Player1](https://github.com/naddiana/Spring-Boot/assets/116998981/12ac05e4-3255-44b5-b0e1-3750f0afe2aa)

### Simulation
![Simulation](https://github.com/naddiana/Spring-Boot/assets/116998981/437c5f13-83cf-4434-a37e-6e69f2991e5c)
![Simulation1](https://github.com/naddiana/Spring-Boot/assets/116998981/af3a7668-4e07-4186-942f-d79a508ff648)

# DataBase
## H2 in-memory configuration
**datasource**

[application.properties](https://github.com/naddiana/Spring-Boot/blob/master/src/main/resources/application.properties)

![application properties1](https://github.com/naddiana/Spring-Boot/assets/116998981/685a010d-a025-4d5e-baa7-7fac4b3c3b7d)

# CRUD Repository
[PlayerRepository](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/repository/PlayerRepository.java)

[SimulationRepository](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/repository/SimulationRepository.java)
![Player+Simulation_Repositiry](https://github.com/naddiana/Spring-Boot/assets/116998981/43aa2df9-68c0-4f66-85b1-eb0552785291)

# Populate DB with fake data

Fake data for `simulation` object

![SimulationRepository](https://github.com/naddiana/Spring-Boot/assets/116998981/b651585d-7d34-4aa8-92e8-0b6c98f23a40)

## Command line runner
**Runner**
[RunnerFillingDB.java](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/utils/RunnerFillingDB.java)

## Service to Populate DB

### Player & Simulation

[PlayerService](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/service/PlayerService.java)
[SimulationService](https://github.com/naddiana/Spring-Boot/blob/master/src/main/java/service/SimulationService.java)

We need to **assign** player to simulation related to `@ManyToOne` relationship (the _many _side). When `JPA` writes objects to DB table/columns, there must be the `id` from `player` as **Foreign Key** in `simulation` table.

`simulation` table must have a column with the **Foreign Key** from `player`: `PLAYER_FK`

In Java `player` is an object. In **DB**, `simulation` table, `player` is an `id` (`PLAYER_FK`), `player` id as a **Foreign Key**

```
public void populate() {

        // locale in english
        Faker faker = new Faker(new Locale("en-GB"));
        List<Simulation> simulations;
        // ref variable creation UUID
        String uniqueID;

        for (int i = 0; i <10 ; i++ ){

            uniqueID = UUID.randomUUID().toString();
            Player player =  new Player();
            player.setId(uniqueID);
            player.setActive(true);
            player.setPlayer( faker.artist().name());
            player.setAge(faker.number().numberBetween(10, 100));

            simulations = simulationService.createFakeSimulations();

            for (int j = 0; j <10 ; j++ ) {
                player.addSimulation(simulations.get(j));
            }
            playerRepository.save(player);

        }
}
```
# Controller
### Rest Controller

![Controller](https://github.com/naddiana/Spring-Boot/assets/116998981/552d0147-f95e-4c06-9b4c-a4645a76e8b5)

## Output
### H2 console

`http://localhost:8089/h2-console/`

`SELECT * FROM PLAYER`

![H2_Player](https://github.com/naddiana/Spring-Boot/assets/116998981/740c8803-ad4e-419b-b50b-2e0899a6da01)

`SELECT * FROM SIMULATION `

![H2_Simulation](https://github.com/naddiana/Spring-Boot/assets/116998981/58f78df7-aa25-4130-b893-a34fda19a2e4)

## Postman API Rest

`http://localhost:8089/api/v1/player/players`


![Postman](https://github.com/naddiana/Spring-Boot/assets/116998981/8ee023f8-604e-4c4d-9045-3abcc98a59e5)



