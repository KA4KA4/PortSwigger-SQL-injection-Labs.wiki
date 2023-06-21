hello lets start 



access the lab and intercept the request and send it to repeater. 



start testing 




first thing we need to make error detect SQL injection. this example we know is that has SQL Injections but in real testing we need to detect if there is sql injection in parameter or not is break and get error from database, error indicate there is sql injection, sometimes when breaks syntax it differs from website to another. this means we must try adding some functions such as single quote ", double Coutes "", slash / or encoding these queries ('-"-/) something like that.

add single quote. 


![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b810e0ab-caa3-456e-83ad-e459f5e9bbd3)



 

now we get error on database means this may be vulnerable to SQL injection. 






in real world bug bounty, there are types of databases such as (Oracle-Microsoft-PostgreSQL-MySQL) and each database has different syntax about handling requests. if you still have error while testing you can use another syntax of database. 
this lab target Oracle database and as i say before it has differ syntex 












we need to know number of columns existing tables.


 
use query added to database to know what will happen in backend 

'UNION+SELECT




