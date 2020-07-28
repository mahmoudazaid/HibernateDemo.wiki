## What is JPA?
The Java Persistence API (JPA) is a specification of Java. It is used to persist data between Java object and relational database. JPA acts as a bridge between object-oriented domain models and relational database systems.

***

## Hibernate Framework
* Hibernate is a Java framework that simplifies the development of Java application to interact with the database. It is an open-source, lightweight, ORM (Object Relational Mapping) tool. Hibernate implements the specifications of JPA (Java Persistence API) for data persistence.

***
### Hibernate Workflow
1. Hibernate connects with the database itself and uses HQL (Hibernate Query Language) to execute the queries, then maps the results to Java objects.
2. The results are mapped to objects based on the properties given in the Hibernate configuration XML file.
3. The database connection from an application is created using the session, which also helps in saving and retrieving the persistent object.
4. Session factory is an interface that helps to create an instance of a session. 

### Note:
There must be only one session factory per database. For example, if you are using MySQL and Oracle in your application, one session factory for MySQL and one session factory for Oracle is maintained. There will not be more than one session factory for MySQL alone.
