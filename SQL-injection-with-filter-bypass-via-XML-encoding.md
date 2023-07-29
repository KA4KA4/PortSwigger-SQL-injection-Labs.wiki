hello, today we are going to solve the last lab in portswigger SQL injection and particularly it has new technique of Blind SQL injection. 

The database contains a users table, which contains the usernames and passwords of registered users. To solve the lab, perform a SQL injection attack to retrieve the admin user’s credentials, then log in to their account.





****



preparing the lab:

goto home page and open burpsuite tool to intercept request. 


![Pasted image 20221211021459](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/ae29f532-d916-451d-a984-1ac3dd056a12)



Let’s click one of those products!




![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/e6774c16-9f59-4015-8bdb-e8cd89712f58)


check stock then send request to repeater 



![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b464614d-5065-42fc-8ab9-e5fce2ededb3)



As you can see, this form is sending a POST request to /product/stock, and it requires a parameter called productId and storeId.



