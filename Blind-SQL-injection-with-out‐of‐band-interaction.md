Hello 



today we are going to talking about new technique of blind SQL injection. 

Blind SQL injection with out-of-band interaction is a technique used when the application is not returning the results of the injected SQL query in the application's response . It involves triggering an out-of-band interaction, such as a DNS or HTTP request, to exfiltrate data from the database.

This technique can be used when the application is blind to the injected SQL. In this scenario, the application may not return any errors or data in response to a SQL injection attempt.

Blind SQL injection with out-of-band interaction can be useful in scenarios where traditional SQL injection techniques are not effective, and can be used to retrieve sensitive information, such as usernames, passwords, or other secrets from the database. ok now let's start.




****



Access the lab and send request to repeater. Port swiggers facilitate testing and detect vulnerable parameter it in (TrackingId)  but in real scenario we should test all of parameters that we encounter during testing.




![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/822a6623-899b-4a22-b40e-b07fafc67246)



now let's start. 





****





 




