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





now we can control response for testing blind SQL Injection. meaning that check response when send regular request and when send break syntax to get error.



send regular request:


![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/6ac79669-f4e9-4d45-808e-c0f405eec9e0)


note size of bytes send response to comparer.


****


then add single quote and send request 




![4](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/8b5bd59e-e6b6-4128-a1c5-c32485bc447e)



note size of bytes send response to comparer.







****





now we have two requests in comparer 




![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b7fd28d5-f5a4-4473-9263-f7cec0e72a11)




-note that two sizes of bytes in two responses it has been add some statement when send regular request and when send malicious request. this is a way of how we can get control of response.

-we will send malicious request and check If our request is done in database. we will know that our request is done when database response included (Welcome back)


-if response with no (Welcome back) this mean our request is invalid 




****






now we need to send condition requests and check if responded with (Welcome back). request will be as following 

 TrackingId=A47stDPTvHMiDM8o' and '1'='1;



- explain: we break syntax of query and make condition request where all conditions must be true for the combined condition to be true. (tracking id and 1=1) you can change and to or but query will execute one of two condition 







****






now send request and check (Welcome back) in response :




![5](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/3c0c9329-a5f1-4410-a50e-859f638032c5)



 Verify that the "Welcome back" message appears in the response. 




****



 Now change it to: ' AND '1'='2  




![6](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/9324abb5-6ca5-410e-b766-1fc2a199c69f)




 Verify that the "Welcome back" message does not appear in the response. This demonstrates how you can test a single Boolean condition and infer the result. 






****




now we can control in requests. we didn't see result but Boolean condition is effect in database because we checked response.



next step is exfiltrate data from database, add query as fowling :


' AND (SELECT 'a' FROM users LIMIT 1)='a


start break query with ' and add and condition to check if a character is exist in users table, then limit is used in SQL if you want limit response to spesefic size and it can be used to determine the offset from the start of the result set, the last =a which checks if the string 'a' is equal to 'a'. Since the subquery is guaranteed to return the value 'a', the entire Boolean expression will always be true.





![7](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/f62660e4-6f2a-42aa-96b6-4eea149a586e)










now check response to see (WELCOME BACK)






![8](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/61c15249-5c62-4be4-9dcf-c2c581da879d)





this query approve that there is table called users in database. 



****




portswigger facilitate for us and give table name called users and columns called username and password.





now execute this command as following :


' AND (SELECT 'a' FROM users WHERE username='administrator')='a





![9](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/1b8df02d-5088-4e9a-b27a-7f7afefd883e)



- Explain: The SELECT statement in the command is intended to retrieve the value a from the users table where the username column equals administrator. By surrounding this subquery with parentheses and comparing it to another literal a using the = operator, the expression will evaluate to TRUE if the subquery returned a result, and FALSE if it did not.



we check our response is true because response is has (Welcome back!)




note that if we change administrator user to anything we will get nothing  look at next photo:





![10](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/2f6173e8-1482-46e7-ac81-9b7221ae293c)






****











after checked username is existing in database. The next step is to determine how many characters are in the password of the administrator user. To do this, change the value to: 




' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)>1)='a







![11](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/46a84170-9f0a-4a6a-a23a-c18dc80f81b0)





we have the same phrase (Welcome back!) in response this mean our request has been successfully processed. we will change number that after password until we don't get welcome back in response.  


' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)>2)='a






![12](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/b307ec46-64d1-4419-806c-f49091fba34d)






continue chanching number that after password word to 19 



![13](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/d4d82c90-25b9-4475-8ac7-d09ed5e27f79)






note that when change to 20 we will not get Welcome Back in response 




![14](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/9957094b-cb66-4e23-9ebe-7ea14310b01f)






this mean determined the length of the password, which is in fact 20 characters long. 



****



after detect length of the password. the next step is to test the character at each position to determine its value. we will use substr query and send request to intruder because This involves a much larger number of requests. the query will be as following:




' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='a



- explain: uses the SUBSTRING function to extract the first character of the password column in the users table where the username column is equal to administrator. The result is then checked if it is equal to the string "a".  







now send to repeater and add on the last character.






![15](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/f548c605-74cc-4a28-a60f-a91bdfe482a7)

 




 To test the character at each position, you'll need to send suitable payloads in the payload position that you've defined. You can assume that the password contains only lowercase alphanumeric characters. Go to the Payloads tab, check that "Simple list" is selected, and under Payload settings add the payloads in the range a - z and 0 - 9. You can select these easily using the "Add from list" drop-down. 








 Launch the attack by clicking the "Start attack" button or selecting "Start attack" from the Intruder menu. after intruder finish press on heist number of lengths you will see password. to check this is correct look at the response of Welcome back word. 





![16](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/86704193-e6ba-4642-bef6-8a92c9c3784c)





 Now, you simply need to re-run the attack for each of the other character positions in the password, to determine their value. To do this, go back to the main Burp window, and the Positions tab of Burp Intruder, and change the specified offset from 1 to 2. You should then see the following as the cookie value: 


' AND (SELECT SUBSTRING(password,2,1) FROM users WHERE username='administrator')='a





![17](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/55d5383e-e628-4f71-a585-a2c6a2c99231)





start attack and look at the hiest number of length 






![18](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/1f128e20-72e6-4fda-9881-88a61e4846ad)





now we get the second character of password. 



Continue this process testing offset 3, 4, and so on, until you have the whole password. note that password is changing 




now password is 6yw30m21rn0ddpp861t2







login as adinistrator and you will solve the lab 








![19](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/85a727e9-051a-4f22-953d-059d3706f820)







thank you 🥇 






