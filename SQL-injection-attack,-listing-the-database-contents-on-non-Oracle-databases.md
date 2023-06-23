hello, let's start! 




access the lab and choose gift category and intercept the request and send it to repeater.

start testing.





first thing we need to make error detect SQL injection. this example we know is that has SQL Injections but in real testing we need to detect if there is sql injection in parameter or not is break and occur error from database, error indicate there is sql injection, sometimes when breaks syntax it differs from website to another. this means we must try adding some functions such as single quote ", double Coutes "", slash / or encoding these queries ('-"-/) something like that.


Note: every parameter is vulnerable until prove reverse 



now i sent single quote ' to see what happen 



![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/0812a08c-933a-42d0-ba8a-3d8ae9586e45)










now we get error this indicate that may be vulenrable to SQL injection 




****






now we need to know number of culmens and datatype of these columns. 













