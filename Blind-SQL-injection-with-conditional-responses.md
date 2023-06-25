Hello, Let's start. 


- what is Blind SQL injection?




Blind SQL injection is a type of SQL injection attack that exploits vulnerabilities in web applications that have a database backend. In a typical SQL injection attack, the attacker is able to extract information from the database by including malicious SQL statements in the input of the web application that are executed by the database In blind SQL injection, the attacker can still exploit the vulnerability even if the application does not return the results of the SQL query directly,  by submitting a series of queries that return a simple true/false answer or by inducing the application to perform actions that allow the attacker to infer information indirectly.


- how to detect Blind SQL Injection?

1) can control response 
2) can control error
3) cause time delay 
4) send response out of band to burp collaborator 




****



now let's prepare our lab for testing, access the lab and intercept the request and send it to repeater. We will be testing in tracking id field. 





![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/43060a1c-bf13-4882-afa1-78285d07d0af)





now we can control response for testing blind SQL Injection. meaning that  






