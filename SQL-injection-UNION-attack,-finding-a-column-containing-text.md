hello



first we need to prepare our lab 


access the lab


turn on burpsuite intercept on 







![6](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/921ac72c-afd7-4747-ae15-e9aa95b64ab9)








choose gift module and send it to repeater. 





![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/c79009eb-e9c7-41b7-b88f-f1f5987cc18c)







now we are preparing for testing, let's start. 






the first thing is that we need to break syntax and make error, we can use ' or " or / or encoding.  





![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/2d2c9a54-7776-4b78-896b-2e6aa05122c5)












we get Internal Server Error . this indicate that maybe vulenrable to SQL injection 


try add this query ( '+UNION+SELECT+NULL, NULL,NULL-- )


- EXPLAIN: - we are breaking the query with single quote and union query to retrieve data from other tables and display result in single value and select query for fetch data from database and null for detect how many columns in tables in database, every NULL value expression of column and we end query with dash dash to tell database is that ending of query 


- note: - every time i added NULL value it an error occurs until add three NULL value error disappear this mean the number of columns that inside tables is three. this mean error will still appear until I add right columns. 











![7](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/162ce408-6709-45f6-8f1e-d5d81681c841)






now we need to know data type of NULL values which mean value maybe string such as (word) or numbers such as 12345. 
note that there are a lot of data type, but we need to know ich string value. 


in real world we need to know datatype because we can replace the value with data version or tables names or columns
 


now replace NULL value with any word




![error](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/8b372040-2f52-4643-b3d6-78decb6e2229)







error happened this mean the column is not string. and will try second NULL value. 





![8](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/da74b675-ebc6-4073-a59e-8ff87a3abc95)





 an error disappears, this mean the second column in tables is contain string.


to solve the lab we need to add value that portswigger give us 



![9](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3313e954-68be-4fe5-afdc-b2df84494428)







add this value in second colum 


![error](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/96949bcf-bde3-4da3-83af-bab88893f2a3)






now we solve the lab 




![11](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/c288394d-41f0-40f2-8d2a-00c5e5549f2d)



thank you 🥇 




