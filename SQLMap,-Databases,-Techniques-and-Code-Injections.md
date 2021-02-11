# SQLMap/Databases/Techniques

## SQLMap and databases

SQLMap is a "penetration testing tool that automates the process of detecting and exploiting SQL injection flaws and taking over of database servers." It supports various databases such as MySQL, Oracle, PostgreSQL, Microsoft SQL Server, and much more.

The fact that SQLMap **supports** different databases, arises some questions: 
- Why it has to **support** specific databases? 
- SQL Injection is not something that has to do with the web application?  🤦
- What is the difference between the different databases and support has to be added? 🤦

The answers are simple: The web application is vulnerable to SQL Injections. SQL Injections, allows you to execute SQL Commands in the SQL database which is being reached by your payload. 

Different databases have different syntax. Thus, when for example you run SQLMap with the **--hostname** flag, if the database is identified as MySql, SQLMap will try to exfiltrate the output of @@**HOSTNAME** . If the database is identified as MSSQL, it will try to exfiltrate the output of @@**SERVERNAME** , and so on.

So, every time a new database comes in to play and SQLMap wants to detect and exploit SQL injections they end up to this new database, it adds support for this new database. 
It adds the new syntax, the new payloads which can detect an SQL Injection for this new database. It adds a new "plugin" for this database in order to check the exact version of the database (are we dealing with MySQL >= 8.0.0 or MySQL >= 5.0.0 ? ) , it adds support in order to read files from the system with this database, it adds support for taking over the system with this database and much more.

## SQLMap and techniques

In order to detect and exploit an SQL Injection, the SQLMap uses specific techniques:

- Stacked queries (S) 
- Union query based (U) 
- Error based (E) 
- Inline queries (I)
- Boolean blind (B)
- Time based blind (T)

# SQL Injections vs Code Injections

## Syntax 

Please allow me to say that an SQL Injection, is a subset of Code Injections which allows us to execute SQL Code. If we were dealing with a PHP Injection, we could execute PHP Code and so on. 

Also please allow me to use the term "command injection" when I execute a command directly to the system. For example if I have something like **system("/bin/ping -c 4 ".$_GET['cmd']);** I can execute code directly to the system.

Would you also allow me to say that I can also perform "bash Code Injection" or probably "sh Code Injection"? For example I could do something like **if [ 1 -eq 1 ]; then echo -n '1' ;else echo -n '' ;fi;** . (Let's avoid "philosophical" discussions "Code injection or Command injection?", "To be or not be?".)

In order to speak for the differences let's take a specific example. Let's talk about PHP Injections and SQL Injections. What's their differences?

- SQL Injections, end up to SQL databases and execute SQL Code.

  PHP Injections, probably end up to a PHP function such as **eval** and execute PHP Code.
- SQL Code has apparently different syntax from PHP Code . (yeah and semantics :'-) . Please allow me to close my eyes on semantics. )

and many more for which I don't care for now. 

## SQL(Map) Techniques vs Command Injection Techniques 

SQLMap has defined its techniques based on SQL Injections and not based on Code injections. Techniques such as the "Union query based (U)" technique, has no meaning in a Code Injection. 

However, "Time based blind (T)", or "Boolean blind (B)" could be used in a Code Injection. Moreover, "Error based (E)" could also be used and more interesting it could be used as a "[Results-based command injection](https://www.researchgate.net/publication/290181384_Commix_Detecting_and_exploiting_command_injection_flaws)" where you can directly obtain the output.

# Theory Sum Up

- SQLMap, adds support for new databases in order support the different syntax, of the different databases.
- SQLMap, uses techniques such as the "Time based blind (T)" technique, which can also be used in Code Injections.
- A time based query for a Code Injection (such as PHP Injection) apparently has a different syntax than a time based query in an MySQL database. But... the same is true for the different databases.