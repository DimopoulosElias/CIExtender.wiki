## New Databases

Location: ```plugins/dbms/*/```

Every database has each own files under the path `plugins/dbms/` . In these files we define for each database how the fingerprinting is being performed, how it reads files from the system, how it take overs the system (e.g UDF technique), how to detect the underlying system and more.

 At this place you can add support for amazing things, especially for the post exploitation.

I have not done a lot of work here. I copied paste the MySQL Plugins and I used them as my "template" and I added support in order to get an **--os-shell** with a "shell_exec()", read files with the **--read-file** and few more things. There are a lot of left overs from the MySQL. As I said, this project is mostly a PoC that "it can be done". You can add support for more functions than "shell_exec" and many more.

It's better to take a look at these files, because I do not have something specific to mention here. Check the ```plugins/dbms/php/``` for the PHP Injections.