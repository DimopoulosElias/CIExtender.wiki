## queries.xml
Location: `data/xml/queries.xml`

In this file you define the queries which are being used during the exploitation. Each database has each own queries. For example this is snippet for MySQL:

```xml
 <dbms value="MySQL">
        <!-- http://dba.fyicenter.com/faq/mysql/Difference-between-CHAR-and-NCHAR.html -->
        <cast query="CAST(%s AS NCHAR)"/>
        <length query="CHAR_LENGTH(%s)"/>
        <isnull query="IFNULL(%s,' ')"/>
        <delimiter query=","/>
        <limit query="LIMIT %d,%d"/>
        <limitregexp query="\s+LIMIT\s+([\d]+)\s*\,\s*([\d]+)" query2="\s+LIMIT\s+([\d]+)"/>
        <limitgroupstart query="1"/>
        <limitgroupstop query="2"/>
        <limitstring query=" LIMIT "/>
        <order query="ORDER BY %s ASC"/>
        <count query="COUNT(%s)"/>
        <comment query="-- -" query2="/*" query3="#"/>
        <substring query="MID((%s),%d,%d)"/>
        <concatenate query="CONCAT(%s,%s)"/>
        <case query="SELECT (CASE WHEN (%s) THEN 1 ELSE 0 END)"/>
        <hex query="HEX(%s)"/>
        <inference query="ORD(MID((%s),%d,1))>%d"/>
        <banner query="VERSION()"/>
        <current_user query="CURRENT_USER()"/>
        <current_db query="DATABASE()"/>
        <hostname query="@@HOSTNAME"/>
```

You can recognize the "CURRENT_USER()" which is used when we use the **--current-user** argument, the "@@ HOSTNAME", etc. The most important one is the **inference query**, which is used for the exfiltration.

In order to ensure that SQLMap will make his job, when we add support for a new Injection, we have to stay close in the philosophy of those XMLs which have been built for SQL Injection.  Apparently not everything is needed in a Code Injection. For example there is no meaning for a "current_db query". You could however add something else there. Just remember what **--current-db** is going to retrieve in your case (the root user? The current directory? For sure it can't bring you the current database in a PHP Injection).

Let's see how this part of XML looks like in the case of PHP Database :

```xml
    <dbms value="PHP">
        <!-- http://dba.fyicenter.com/faq/mysql/Difference-between-CHAR-and-NCHAR.html -->
        <cast query="strval(%s)"/>
        <length query="CHAR_LENGTH(%s)"/>
        <isnull query="is_null({0})?0:{0}"/>
        <delimiter query=","/>
        <limit query="LIMIT %d,%d"/>
        <limitregexp query="\s+LIMIT\s+([\d]+)\s*\,\s*([\d]+)" query2="\s+LIMIT\s+([\d]+)"/>
        <limitgroupstart query="1"/>
        <limitgroupstop query="2"/>
        <limitstring query=" LIMIT "/>
        <order query="ORDER BY %s ASC"/>
        <count query="strlen(%s)"/>
        <comment query="-- -" query2="/*" query3="#"/>
        <substring query="MID((%s),%d,%d)"/>
        <concatenate query="CONCAT(%s,%s)"/>
        <case query="%s?1:0"/>
        <hex query="bin2hex(%s)"/>
        <inference query="ord(substr((%s),%d-1,1))>%d"/>
        <banner query="phpversion()"/>
        <current_user query="posix_getpwuid(posix_geteuid())['name']"/>
        <current_db query="DATABASE()"/>
        <hostname query="gethostname()"/>

```
Pay attention to the **"isnull query"**, "current_user query", the "hostname query", the "banner query" and of course the "inference query". 

*Why do I use "%d-1" inside the query "inference query"? I will leave that as an exercise for the reader.*

You can also note, that many queries have not been changed. Not because PHP uses the same queries, but because they don't have any sense for a PHP Injection (or because I have not used these arguments of SQLMap yet). For example, if you use the flag "--current-db" with a PHP Injection, it will fail, because the "DATABASE()" means nothing for PHP.