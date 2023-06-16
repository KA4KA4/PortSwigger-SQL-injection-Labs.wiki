Hello, start the lab 




first start the lab, then goto home page 



![4](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/91120dd1-6440-4c75-97ab-3db3ef170467)







turn on burp suite intercept request 




![6](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/59519185-098a-4081-9a4b-50577c169742)



choose Accessories category, send request to repeter 




  
![7](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/ddba120a-0222-4ed3-90bc-af974587cc45)





****


after prepare our lab now we can start for testing 





this example we know is that has SQL Injections but in real testing we need to detect if there is sql injection in parameter or not is break and get error from database , error indicate there is sql injection, some times when breaks syntax it differ from website to another. this mean we must try adding some functions such as  single coute " , double coutes " , slash / or encoding this queries ('-"-/)something like that 

all of syntax depended on how website and data base handling your request 




so now add single 





![8](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/ed67bef6-2e02-449d-9def-b01f364e79e3)





Observe that an error occurs. 






now we need to use SQL query to to detect number of columns 

- unuin is query that use to gather information from another tables from database , it using to combine the results of multiple SELECT statements into a single result set , This can be useful when you need to retrieve and aggregate data from multiple tables or databases. 




- NULL is used to detect numbers of columns in database and it differ from database to another.
we can use another thing replace NULL (' ORDER BY 1--) dont forget to change number before -- until error disapear 





this lab we just need to know number of columns we don't need to get data from dtabase 


if we need to get number of columns we will use 


'union+select+NULL--  




![9](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/d902dd7a-7bf2-4ee9-bab1-27aec33088a0)






we get error, this mean number of columns is not one,try add null value untill error disapear






![10](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b430792d-a3c6-4acf-ad0c-b1ce7c9fe97c)





now we solve the lab, thankyou 💯 



this lab we just need to know number of columns we don't need to get data from dtabase 


if we need to get number of columns we will use 


'union+select+NULL  


















