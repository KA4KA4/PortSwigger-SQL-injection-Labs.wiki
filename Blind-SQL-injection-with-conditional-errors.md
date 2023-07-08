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









