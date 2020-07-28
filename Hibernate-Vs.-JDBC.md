## 1. Impedance Mismatch
* Hibernate mainly solves the object-relational impedance mismatch problems that arise when a relational database is connected by an application written in an object-oriented programming language style.
#### Note:
* Object-relational impedance mismatches is just a fancy way of saying that object models and relational models do not work very well together.  
* Object-relational impedance mismatches arise due to data type differences, manipulative differences, transactional differences, and structural and integrity differences.
* [More Details](http://hibernate.org/orm/what-is-an-orm/)

***
## 2. Object Mapping
* In JDBC, you need to write code to map the object model’s data representation to a relational model and its corresponding schema. 
* Hibernate itself maps Java classes to database tables using XML or by using annotations.
***
## 3. HQL
* Hibernate uses HQL (Hibernate Query Language), which is similar to SQL, but Hibernate’s HQL provides full support for polymorphic queries. 
* HQL understands object-oriented concepts like inheritance, polymorphism, and association
* [More Details](https://www.roseindia.net/hibernate/hibernate4/hibernatePolymorphicQueries.shtml)
***
## 4. Database Independent
* Hibernate’s code is database-independent because you do not need to change the HQL queries (with a few exceptions) when you change databases like MySQL, Oracle, etc. 
***
## 5. Minimize Code Changes
#### If new column added to the table then
* In JDBC you need to edit the SQL query and change the code to get the new column value from the result set
* In Hibernate you just need to add it in the entity class and get the value from the object
***
## 6. Reduce Repeat Code
* Hibernate reduces the amount of repeating lines of code, which you can often find with JDBC. 
***
## 7. Lazy Loading
* Lazy loading is a concept where we delay the loading of the object until the point where we need it we can achieve it with Hibernate 
***
## 8. Avoiding Try-Catch Blocks
* JDBC will throw SQLexception, which is a checked exception. So you will be writing “try-catch” blocks in your code.
* Hibernate handles this by converting all JDBC exceptions to unchecked exceptions. Therefore, you need not waste your time implementing try-catch blocks. 
***
## 9. Transaction Management
* In Hibernate transaction is a group of operations to be performed under one task. 
    * If all the operations in a group succeed, then the task is finished and the transaction is successfully completed. 
    * If one of the operations fails, then the whole task fails, and thus the transaction also fails.

![hibernate transaction](https://github.com/mahmoudazaid/HibernateDemo/blob/master/images/hibernate_transaction.png)

* In JDBC if a transaction is a success you need to commit. Otherwise, you need to perform a rollback with the following commands
    * `con.commit();`
    * `con.rollback();`
***
## 10. Associations
* Associations like one-to-one, one-to-many, many-to-one, and many-to-many can be achieved easily in Hibernate by using annotations, mapping the object entity of the required table. 
* [More Details](https://docs.jboss.org/hibernate/orm/3.3/reference/en/html/associations.html)
***
## 11. Hibernate Caching
* Hibernate provides a caching mechanism, which helps reduce the number of hits, as much as possible, that your application makes to the database server.which will affect the performance in a positive way.
***
## 12. Connection Pooling
* The connection pool is a cache of database connections so these connections can be reused from the cache when the application tries to connect to the same database in the future which increases the performance. We can achieve this connection pooling in Hibernate. 
***
