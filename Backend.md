# Diary backend

_Work in progress_

***

**TODO:** Describe backend details here.

- Languages: Kotlin, Java
- Spring Boot 2.0
- SQLite database
- raw JDBC Template
- Mostly layered architecture. DDD, CQRS would not fit :/

### Why no ORM like Hibernate?
I don't think Hibernate would deal with inherited entities and make well-optimized queries. Also, I'd like to write functionalities provided by Spring Data JPA from scratch (my own implementation of repositories, paging and sorting etc...)

My databases schema is too `custom` and I would have put more effort trying to map it with ORM than I did writing _raw_ SQL queries.

### Why SQLite?
I acknowledged that this app's target is not to be a big traffic website. It can be considered as standalone application, where each user can have it's own instance, even offline. This is the area where SQLite applies better than client-server SQL engines.

[https://www.sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html)

