hello lets start



hello, let's start!

access the lab and choose gift category and intercept the request and send it to repeater.

start testing.

first thing we need to make error detect SQL injection. this example we know is that has SQL Injections but in real testing we need to detect if there is sql injection in parameter or not is break and occur error from database, error indicate there is sql injection, sometimes when breaks syntax it differs from website to another. this means we must try adding some functions such as single quote ", double Coutes "", slash / or encoding these queries ('-"-/) something like that.

Note: every parameter is vulnerable until prove reverse




now I sent single quote ' to see what happen. 






![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/8fff7884-4f59-40d7-bfba-29da5ee5d6cf)








now we get error. note that maybe vulnerable to SQL injection







****





portswigger facilitate process and give us name of database it's Oracle but in real world while testing you should test every parameter. now we need to select number of columns. but before select number of columns we need to use union  select .this a query used to retrieve sensitive information from other columns and set statement in single raws . in oracle the query should refer to dual table . dual is default table inside information scheme in database of oracle .it contains a single row and a single column.


syntax will be as follwing 


'UNION+SELECT+NULL,NULL+FROM+DUAL--


- UNION: This operator takes the results of two or more SELECT statements and combines them into a single result set, discarding any duplicate rows that may exist between the two SELECT statements.


- SELECT NULL: This is the first SELECT statement in the UNION, which selects a single NULL value in the first column.

- NULL FROM DUAL: This is the second SELECT statement in the UNION, which uses the DUAL table to select a single NULL value in the second column.
- --: This is a comment in SQL syntax that indicates the end of the query. Anything after this is ignored.






now we need to test number of columns by add NULL value and end query with from dual . follow  me 





![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/92a242de-7978-4513-a398-f5a964071ff0)







result indicate that there are two columns in table. note if you add 3 NULL value an error will happen because number of columns is not three. it's two. 



****





now we need to detect which column is string. we will add string in each column and send request if response is ok this mean column has datatype  string  but if we get error this mean column is not string may be anything else. 



query will be as follwing 


'UNION+SELECT+'asd','asd'+FROM+DUAL--





![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/c68cb871-de01-479a-8801-ebac28f83026)





response ok. this mean datatype of two column is string and we can use two columns to extract usernames and password. 





****







now we need to know syntax of oracle database to extract table name then extract username and password columns name. 



portswigger has cheat of syntax of databases. check this link https://portswigger.net/web-security/sql-injection/cheat-sheet

another way. we can search on google to extract table names that exist information scheme. 

every database while creating. it has static default tables, and every table has static default columns exist in database all of information exist in information scheme.











