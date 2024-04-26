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



