Hello 


today we are going to talking about new technique and type of blind SQL Injection (time delay)



- blind SQL Injection is when attacker interact and get sensitive information from database by adding queries. this type of SQL Injection attack information will not come back to our response. but we can use conditional time delays to extract information. 

- For example: adding conditional query and tell database if username is already existed in database delay response ill execute .if not it will returned directly .





****
****





now let's start the lab. access the lab, then send request to repeater. 








![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/2fd68fcc-5c43-48ae-a8ed-027f89592223)





****



 first of testing we need determine type of database for send a valid query. portswigger facilitate process and collect the most of queries in one web page , check this link https://portswigger.net/web-security/sql-injection/cheat-sheet , and check time delays , and choose PostgreSQL


Note: in real live testing you should test all of queries until you get valid querie and will be successful 


![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/204095e8-7121-4fb4-9d02-66b176615292)







****






- query will be ass following:

' || pg_sleep(10)--

- Explain: start break syntax of query with ' then use || concatenation operator in SQL that concatenates two strings, then use pg_sleep function this function built in PostgreSQL database that causes the query execution to pause for 10 seconds and finish query with -- comment to tell database ending of querie and the rest will be ignored





- now send request and see hat happen :



![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/228f1b91-2ca6-4b87-8253-808a80bc1436)







response has been delaying for 10 seconds. this indicate that the query is valid, and parameter is vulnerable for blin SQL injection.





****




the next step is confirmed that the users table exists in database. every relational database management has information scheme, and this is built-in databases. 







