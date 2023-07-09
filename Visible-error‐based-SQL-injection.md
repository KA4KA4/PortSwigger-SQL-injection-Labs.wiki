hello today we are going to talk about other type of SQL Injection Vulnerability 

The application uses a tracking cookie for analytics and performs a SQL query containing the value of the submitted cookie. The results of the SQL query are not returned. 


so let's start the lab 



access the lab and intercept request and send request to repeater. 






![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/d9a9c788-0b15-4c6e-8110-7526e8c9aef9)








now Trying to make an error on the application. in real life testing we try test every parameter in application meaning that maybe vulnerable for any vulnerability not just SQL Injection 






when send regular request without any quotation:




![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3baa750b-7c52-4d5b-8c59-f2622cc115b5)







it's regular response. now we need to break syntax to check error because error indicate that there is SQL injection.





![5](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/2e414a89-57c8-4738-aad5-36ad925c6e70)
























