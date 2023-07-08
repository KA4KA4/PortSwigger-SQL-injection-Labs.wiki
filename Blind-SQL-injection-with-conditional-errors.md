hello 



this lab of sql injection target type of blind sql injection (conditional errors) which is directed by break query as first then see response. 


there are types of Blind SQL injection:

  -  Conditional Response blind SQL injection
  -  conditional errors blind SQL injection
  -  Time Delay blind SQL injection
  -  Out-of-Band blind SQL injection



this lab targets conditional errors blind SQL injection.


Let’s click on Gifts button and then use its request within Burp Repeater to inject a bad character into category parameter.


Ok, by now you got access to the lab’s welcome screen inviting you to hack




![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/5f3360e2-cddf-4648-9dee-2b7e5df4858f)






As in the previous lab, we need to extract admin credentials from the lab’s SQL database. A brief summary of steps needed for doing that:


   1) Find SQLi entry point
   2) Identify amount of active columns
   3) Determine the type of Data Base in use
   4) Identify table and column names
   5) Extract credentials




Let’s click on Gift button then send to repeater . check tracking id field, adding single quotation and see what happen:





![1](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/8f872030-15cc-4377-b956-8ea5db68ca7f)







A syntax error [500 Internal Server Error] was received. error display in response request. now add two quotations:




![2](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/59bb86e7-95fa-42bd-bab6-f27eb73718cf)




Verify that the error disappears. this mean that we can control the syntax that has been sending to server.

- for example can send condition and when the condition is successfully it appears error  

- if the first character in password admin is a. divide 1/0 , this condition will be appending error with eternal server error in responding if 
  character a in password administrator exists. if not exist responding will be ok. 






****






my control in database is based on errors that coming from database 



now try adding other queries after first query and this queries maybe make error. 





open cheat cheat from this link https://portswigger.net/web-security/sql-injection/cheat-sheet to get query quickly and editing based on scenario. 

we will try the quiries in Conditional errors field 








![3](https://github.com/KA4KA4/PortSwigger-SQL-injection-Labs/assets/101402676/21a46fc3-908d-4502-aba8-084922d664fe)


Query:  SELECT CASE WHEN (YOUR-CONDITION-HERE) THEN TO_CHAR(1/0) ELSE NULL END FROM dual 

- Explain: in this query execute first condition (for example first charcutier of admin password) and if this exist the second condition will execute (1/0) and result is[enternal server error].

if the first condition does not exist it will ignore second condition (TO_CHAR(1/0)) and will execute the last of the queries (ELSE NULL END FROM dual)















