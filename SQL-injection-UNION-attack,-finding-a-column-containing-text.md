hello



first we need to prepare our lab 


access the lab


turn on burpsuite intercept on 







![6](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/921ac72c-afd7-4747-ae15-e9aa95b64ab9)








choose gift module and send it to repeater 





![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/c79009eb-e9c7-41b7-b88f-f1f5987cc18c)







now we are prepare for testing , lets start 






the  first thing is that we need to break syntax and make error, we can use ' or " or / or endoding  





![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/2d2c9a54-7776-4b78-896b-2e6aa05122c5)












we get Internal Server Error . this indicate that maybe vulenrable to SQL injection 


try add this query ( '+UNION+SELECT+NULL,NULL,NULL-- )


- EXPLAIN :- we are brek the query with single coute and union query to retrive data from other tables and display resault in single value and select query for fetch data from database and null for detect how many columns in tables in database, every NULL value expression of column and we end query with dash dash to tell database is that ending of query 


- note:- every time i added NULL value it an error occurs untill add three NULL value error disapear this mean the number of colimns that inside tables is three. this mean error will still apear untill i add right columns 











![7](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/162ce408-6709-45f6-8f1e-d5d81681c841)




