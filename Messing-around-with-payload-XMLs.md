It is extremely easy to detect any Injection with SQLMap.

Go to `data/xml/payloads/`, choose the xml for the technique you want to use and add your payload

Let's use `data/xml/payloads/time_blind.xml` :

```xml
    <test>
        <title>PHP Code injection</title>
        <stype>5</stype>
        <level>1</level>
        <risk>1</risk>
        <clause>0</clause>
        <where>1</where>
        <vector>${eval("if([INFERENCE]){sleep([SLEEPTIME]);}else{sleep(0);}")}</vector>
        <request>
            <payload>${eval("if([RANDNUM] == [RANDNUM]){sleep([SLEEPTIME]);}else{sleep(0);}")}</payload>
        </request>
        <response>
            <time>[SLEEPTIME]</time>
        </response>

        <details>
            <dbms>MySQL</dbms>
            <dbms_version>&gt;= 5.0.12</dbms_version>
        </details>
    </test>
```

**Don't change the details at this point because it will break SQLMap.**

Add as many payloads as you want, for any kind of Code Injection. Then use the **--dbms=MySql** and **--technique=T** .

Only this little change will detect the Injection. 

**But** it will finally report it as "false positive" or un-exploitable, although it will probably wont be a false positive. 

This is a "dirty", "easy" way to add support and detect Code Injections or at least have an indication that Code Injections might exist. In no case you are going to exploit it. Think of it as using SQLMap for fuzzing Code Injections :-) .

Why it can't exploit it? Because you have not added support for PHP. This Injection will be identified as an Sql Injection and the database as "Mysql >= 5.0.12" . So the exploitation will be based on the Syntax of MySql. 

Why it detects it as a false positive? Because, when you "hardcode" your payload for the PHP Injection you use **==** which is the "equal" in PHP. However, during the checks for false positive the **=** will be used, which is the equal sign for MySql and for sure not the "equal" sign for PHP. When you try to add support for SHELL/bash, things get crazier because we also have differences in ">", "<" and so on.