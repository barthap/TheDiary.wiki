# Diary backend

_Work in progress_

***

## About

- Languages: Kotlin, Java 8
- Spring Boot 2.0 (Web, Security, JDBC)
- Gradle
- SQLite database
- raw JDBC Template
- Mostly layered architecture. DDD, CQRS would not fit :/

### Why no ORM like Hibernate?
I don't think Hibernate would deal with inherited entities and make well-optimized queries. Also, I'd like to write functionalities provided by Spring Data JPA from scratch (my own implementation of repositories, paging and sorting etc...)

My databases schema is too `custom` and I would have put more effort trying to map it with ORM than I did writing _raw_ SQL queries.

### Why SQLite?
I acknowledged that this app's target is not to be a big traffic website. It can be considered as standalone application, where each user can have it's own instance, even offline. This is the area where SQLite applies better than client-server SQL engines.

[https://www.sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html)

# Basic configuration
This is Spring Boot application, everything you should know is in the [official docs](https://docs.spring.io/spring-boot/docs/2.0.6.RELEASE/reference/htmlsingle/).

### application.properties - Basic configuration
File location: `src/main/resources/application.properties`
```yml
server.port=8081

# Basic auth credentials needed to access the REST API
security.username=demo
security.password=demo

# Allowed CORS origin, set it to client app location (for example http://localhost:3000)
client.origin=*

# SQLite database file
database.filename=diary_demo.db

# Directory with files uploaded by app
upload.root=uploads
```

# How to run/build
### With IntelliJ / other IDE
Just import the Gradle project

### To run server with Gradle:
Use `bootRun` Gradle task:
* Go into `Backend` directory:
```
./gradlew bootRun       for OS X/Linux
gradlew.bat bootRun     for Windows
```

### To build jar
Use `assemble` Gradle task:
* Go into `Backend` directory:
```
./gradlew assemble        for OS X/Linux
gradlew.bat assemble      for Windows
```
The built jar file will appear in `/build/libs` directory.

To run the jar properly, you have to copy `diary_demo.db` and `upload` (_dir_) to directory
containing _jar_ file. Then, just run
```
java -jar diary-0.1.2-SNAPSHOT.jar
```