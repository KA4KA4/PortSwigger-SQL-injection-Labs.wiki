hello 

the first thing must know in real life is to detect SQL injection or not. to detect we need to get error from database to see how database handling requests that coming from user 


we can make error by add ' or " or / & or encoding 


add ' in parameter


![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b6f7e290-7b94-4c02-96a2-04bff0e8f290)



now we get (internal server error)





now we need to detect number of columns that inside tables to extract usernames and passwords, we will add this query below

 'UNION+SELECET+NULL,NULL--


  
- EXPLAIN: - first query we break syntax with (') to ensure there is SQL injection and database handling our requests, then use UNION+SELECT whereas union select is query using for retrieve data from other columns in single value, then use NULL this value is used to detect numbers of columns in database. it differs from database to another. we can use another thing replace NULL (' ORDER BY 1--) don't forget to change number before -- until error disappear. and end our query with -- to know the database ending of query.







now we still add NULL Value untill error disappear and this indicate number of columns 





write  'UNION+SELECT+NULL,NULL--






![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/9a3662c4-03cc-4fe1-b04d-1c53096dd854)





good now we know number of columns. the next step is know names of table and columns.

- note:- in real life bug hunting you didnt know anything of database but you can get it via knowing version of database then know get that from information scheme 





-information scheme is default tables and columns and relationships and structure of data that created into database while creating. this static and differs from database to another 





portswigger help us and give name of columns and name of table. 







now we need to get usernames and password of users 
add the query :-

'UNION+SELECT+username,password+FROM+USERS--


- EXPLAIN :- the query is refer to make union two columns into table called username and password get that from table ncalled users and retrieve them together 



![5](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/a8e1806e-ef76-4e70-b7d6-bcbdf3a13d78)




after add qwery refresh page and we will see usernames and passwords 



to solve the lab just need password of admin username, we can find it in previous page 


![8](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/4e2aae22-d795-4338-a772-1dd7cd0d2d6a)





open login page and login with admin user and add password 







![9](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3afbf840-e55f-4b77-b4cd-464ef6c6daae)



and now we solve the lab 🥇 


thank you ....

 









