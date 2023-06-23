hello, let's start! 




access the lab and choose gift category and intercept the request and send it to repeater.

start testing.





first thing we need to make error detect SQL injection. this example we know is that has SQL Injections but in real testing we need to detect if there is sql injection in parameter or not is break and occur error from database, error indicate there is sql injection, sometimes when breaks syntax it differs from website to another. this means we must try adding some functions such as single quote ", double Coutes "", slash / or encoding these queries ('-"-/) something like that.


Note: every parameter is vulnerable until prove reverse 



now i sent single quote ' to see what happen 



![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/0812a08c-933a-42d0-ba8a-3d8ae9586e45)










now we get error this indicate that may be vulnerable to SQL injection. 




****






now we need to know number of columns. use this query. 





'UNION+SELECT+NULL,NULL--




![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/61e7a799-0ab0-46bd-8a4d-d4a0c3c9d565)





'UNION+SELECT+NULL,NULL--

- Explain: start break the query by add single code (') then use union select this is a query used to retrieve sensitive data from other columns and set result in single Rows. then use NULL value for knowing number of columns in tables. each Value Number represent of column number. we can select number of columns by using order by 1-- and ad after number 1 represent number of columns too. ending the query by add (--) is comment used to ending the query and any thing comes after comment will be ignored. and this way how database handling queries that comes from user.









****





after knowing number of columns, we need to know datatypes of these columns. there are a lot of datatypes in programming language, but we want string because that we To make up for his place with usernames and password column. 






now change NULL Value with string 




![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/7458f7b6-301e-4ccf-9133-256fb018e254)







Cool the 2 columns are string. 






****







now we need to determine the name of this table and the columns it contains, then retrieve the contents of the table to obtain the username and password of all users. 




the address of lab indicates that lab does not intend non-Oracle databases this mean database maybe on of the following (Microsoft - PostgreSQL - MySQL)





by default when create database to the first time this something called information scheme 

-  information scheme is default database is that created when create database for the first time. this defines the structure and scheme of own database.
each table and column that developer create it added into information scheme.
basically information scheme views are read-only, system-defined views that provide metadata information. 



