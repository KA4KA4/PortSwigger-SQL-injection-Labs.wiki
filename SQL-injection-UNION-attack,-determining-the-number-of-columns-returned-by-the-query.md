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









