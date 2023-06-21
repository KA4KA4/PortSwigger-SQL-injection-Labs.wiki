hello, lets start


first to solve the lab Make the database retrieve the string: '8.0.33-0ubuntu0.20.04.2'


![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/4582a888-8939-4513-9052-addad98be77c)






access the lab and intercept the request and send it to repeater.

start testing

first thing we need to make error detect SQL injection. this example we know is that has SQL Injections but in real testing we need to detect if there is sql injection in parameter or not is break and get error from database, error indicate there is sql injection, sometimes when breaks syntax it differs from website to another. this means we must try adding some functions such as single quote ", double Coutes "", slash / or encoding these queries ('-"-/) something like that.

add single quote




![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b810e0ab-caa3-456e-83ad-e459f5e9bbd3)




now we get error 



in real world bug bounty, there are types of databases such as (Oracle-Microsoft-PostgreSQL-MySQL) and each database has different syntax about handling requests. if you still have error while testing you can use another syntax of database. this lab target MySQL and Microsoft database and as i say before it has differed syntax.






so open cheat of portswigger in ths link https://portswigger.net/web-security/sql-injection/cheat-sheet




and choose syntax of MySQL or Microsoft, i choose MySQL 



![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/5ed03358-e64d-4ed9-84a6-88d6bb92fabe)








after know structure query of database we need to know number of columns 


'UNION+SELECT+NULL,NULL#



- Explain: using union select to retrieve sensitive information from other columns and set information in one Raws. then use NULL value to placeholder for the column value and to know number of columns. then terminate query by add # it used to try to terminate the rest of the query and prevent any errors from occurring.





add qury in bursuite 



![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/69835436-aa68-4e8b-831d-72506bc675a4)




****





now open cheat of portswigger and goto database version 




![4](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b6f36582-4e05-4795-9ce9-1378dbbe4559)






note that MySQL and Microsoft has the same query when write version (@@version)





now add query with version of database
 'UNION+SELECT+@@version,NULL#







![7](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/0e0c2368-436b-4618-be2e-0c92a8c08ea8)





ok response , to make sure that our query is done successfully looking for in response of database version 




![8](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/4eb87f3e-1a93-4eb6-8326-825f41e618ef)






this is in the last of the page 




now we solve the lab . thank you 🥇 





