hello, let's start he lab 




access the machine and go to gift module then intercept request then send request to repeater.







in real world bug bounty, we need to get error in response of request to detect SQL injection on website. and from error we can know how database handling requests that come from user 

we can get error by adding " or  ' / or * or encoding or ....








so now get error: -



![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3f03d412-a4d0-43ea-97c4-f53feda07f8d)




as you can see we get internal server error, this indicate that maybe SQL injection


it's time for testing. 



remember this sentence: The doctor does not know the exact condition of the patient until he is examined.







now we can use query of SQL injection to know number of columns. 


'+UNION+SELECT+NULL,NULL--

-EXPAIN : the query use union select. this is query used to retrieve data from other columns and get it in single row. then the second method, 






