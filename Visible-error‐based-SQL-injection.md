hello

today we are going to talk about other type of SQL Injection Vulnerability 

The application uses a tracking cookie for analytics and performs a SQL query containing the value of the submitted cookie. The results of the SQL query are not returned. 


so let's start the lab 



access the lab and intercept request and send request to repeater. 





![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/f5e91aeb-a58d-4453-9456-2e979b072b10)









now Trying to make an error on the application. in real life testing we try test every parameter in application meaning that maybe vulnerable for any vulnerability not just SQL Injection 






when send regular request without any quotation:




![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3baa750b-7c52-4d5b-8c59-f2622cc115b5)







it's regular response. now we need to break syntax to check error because error indicate that there is SQL injection.





![5](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/2e414a89-57c8-4738-aad5-36ad925c6e70)









now we get error. this error indicates that this application maybe vulnerable to SQL Injection.




- note: two statement error disappear when try close query with double quote '' 



![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/670d7927-74de-430c-be89-d31e307c2a0d)




and when delete one quote and add comment as following? 





![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/aa4a6dc4-e596-4f3c-b1de-85774f831b6f)





there is no longer receive an error. This suggests that the query is now handling and valid. 








****






after testing and release the query start with ' and end with -- we can crate our query inside these (' --)




we can Extracting data via visible error messages meaning that we can potentially elicit error messages that leak sensitive data returned by your malicious query. 







now use this query:


' AND CAST((SELECT password from users limit 1) AS int)--




- explain: first break the query with single quote then used cast to select a password from table users and use a limit 1 option cause I want display one number of rows that are returned by a query. This is useful for situations where a large number of rows are returned. then use AS int because the CAST function which is converting the password value retrieved from the users table to an integer data type. finish the query by add -- to tell database ending of query .





 















