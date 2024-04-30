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

