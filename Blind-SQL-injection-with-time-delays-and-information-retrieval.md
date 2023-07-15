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





the next step is use conditional true query to confirm that true or false condition execute in database, it will delay 10 seconds if not response will return directly. 



this query that we will use in request but with editing. the query will be as following:



 ' || (SELECT CASE WHEN (1=1) THEN pg_sleep(10) ELSE pg_sleep(0) END)--


- Explain: first break the query with single quote ' then use || this is concatenation operator that concatenates two strings, then use conditional query to check if 1 is equal 1 function pg_sleep  will execute and delay will happen for 10 seconds. if conditional query is not equal database will ignore function pg_sleep and will execute the last of query that what after ELSE and response will return directly. ending our query with -- to ignore what comes after.




now send request with the query as following:



![6](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/713cdaad-28e1-426a-be54-6ac8eff61613)




delay has been happening in response and response returned after 10seconds.








****





but if we add false condition response will return directly as following:



![7](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3f458165-ae41-4806-bd7e-f6d3810972a4)





note that response didn't take long time to return





****









now we will use condition request to check if username is existing into database or not. as we knew in previous steps if user is already exist delay will happen f not response will not take long time to back 






we will use previous request but with change the condition that into between brackets. 




 ' || (SELECT CASE WHEN (username='administrator') THEN pg_sleep(10) ELSE pg_sleep(0) END) from users--


- Explain: 




![8](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/700bf396-f3f3-4965-85b4-cf592dee5b0f)





