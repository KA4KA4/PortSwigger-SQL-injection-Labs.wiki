Hello 


today we are going to talking about new technique and type of blind SQL Injection (time delay)



- blind SQL Injection is when attacker interact and get sensitive information from database by adding queries. this type of SQL Injection attack information will not come back to our response. but we can use conditional time delays to extract information. 

- For example: adding conditional query and tell database if username is already existed in database delay response ill execute .if not it will returned directly .






to solve the lab we need password of administrator users.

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


- Explain: first break the query with single quote ' then use || this is concatenation operator that concatenates two strings, then use conditional query to check if 1 is equal 1. function pg_sleep  will execute and delay will happen for 10 seconds. if conditional query is not equal database will ignore function pg_sleep and will execute the last of query that what after ELSE and response will return directly. ending our query with -- to ignore what comes after.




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


- Explain: first break the query with single quote ' then use || this is concatenation operator that concatenates two strings, then use conditional query to check if administrator user is existing users table in database or not. function pg_sleep  will execute and delay will happen for 10 seconds. if conditional query is not existed in database will ignore function pg_sleep and will execute the last of query that what after ELSE and response will return directly. ending our query with -- to ignore what comes after.





![8](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/700bf396-f3f3-4965-85b4-cf592dee5b0f)




note that delay is happen and delay return response is true. meaning that administrator user is existing in users table. 



- Note: 








****





the next thing we are going to do is enumerate the password length. we ill use the same previous query but with some editing. editing will be as following:



 ' || (SELECT CASE WHEN (username='administrator' and LENGTH(password)>1) THEN pg_sleep(10) ELSE pg_sleep(0) END FROM users)--
 

- Explain: first break the query with single quote ' then use || this is concatenation operator that concatenates two strings, then use conditional query to check if administrator user is existing users table in database or not. in the same bracket add function called LENGTH to check length of password and dd >1 to know the length. we will change number 1 until delay response does not happen. this mean number will not response the number is greater than length. function pg_sleep  will execute, and delay will happen for 10 seconds. if conditional query is not existed in database will ignore function pg_sleep and will execute the last of query that what after ELSE and response will return directly. ending our query with -- to ignore what comes after.




now send request as following :




![9](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/0b4a145a-cb66-45e3-ac98-601578341372)






delay is happen. now change number 1 to number 2 and check response :


![10](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/30acd208-0c5d-4957-a967-ec943caef920)





delay is happen too. Keep changing the number until response delay disappear. after changed the number to number 19 delay response is exist :



![11](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/301a6e89-326d-437a-946d-1f9b2d2a8109)




note when change the number to number 20 response will returned directly:


![12](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3d446811-9dfb-428b-8852-a7a6fb51066b)






this mean the length of password is 19 charachter



****






the next step is determining each character in password. we will use burp intruder. send request to intruder :





![13](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/51691275-bebb-4c07-a046-4fa1fec19148)



and we will use the same previous query with some of changing. e will remove function LENGTH(password)>1 and add substr function to determining each character in length password.



the query will be as following:




' || (SELECT CASE WHEN (username='administrator' and SUBSTRING(password,1,1)='a') THEN pg_sleep(10) ELSE pg_sleep(0) END FROM users)--



- Explain: first break the query with single quote ' then use || this is concatenation operator that concatenates two strings, then use conditional query to check if administrator user is existing users table in database or not. in the same bracket add function called SUBSTR to extract each character in password and password to detect column name and 1,1 to detect password from and to but in this situation we will send request to intruder and change first number then use = a it use a as variable which mean when number 1 in substr string character is detected it will equals it with a variable and detect first character of password length. then use function pg_sleep  will execute, and delay will happen for 10 seconds. if conditional query is not existed in database will ignore function pg_sleep and will execute the last of query that what after ELSE and response will return directly. ending our query with -- to ignore what comes after.





for more information about SUBSTR check this link https://www.w3schools.com/sql/func_mysql_substr.asp







after send request to intruder go to payloads and select payload types then select brute forcer:


![14](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/545fb238-60fd-406f-9bc2-0228660c34bf)



this will detect a-z A-Z 0-9


and min length add 1 and max length select 1 which mean will change number with each parameter. then send request. 




Note:  Burp Intruder monitors the time taken for the application's response to be received, but by default it does not show this information. To see it, go to the "Columns" menu, and check the box for "Response received". 


![15](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/1f411038-0dae-4523-9577-4a8cdfe82bbe)




The highest number in response received is the valid number and this figure is the time in response.



go back to number 2 and change to number 2 as following and start attack:




![16](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/1328ac70-b9f1-4db6-bea6-2a2a36107efa)





now we detect character number 2 in password. keep changing this number and detect the valid in from response receive in the height number until detect 20 character 



we solved the lab. thank you ....
