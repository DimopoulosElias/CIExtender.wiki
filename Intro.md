Please let me stop putting double quotes around the word "Database".

By now we have all understood that apparently there is no such thing as "PHP Database" or "SHELL Database". It's the way we are going to add support to SQLMap. The same way we could add a new "SQL Database" to SQLMap, we are going to add support for "PHP Injection". By adding a new PHP "Database" .

# Files we need to change

This game never ends. SQLMap is open source so you can edit/add/delete code as your needs change. 

I will try to focus on the most important files I have changed so far and I will split them in 5 main categories:

1. queries.xml
2. XMLs for payloads
3. PHP plugins
4. SQLMap's generic plugins
5. Core files

There are other files which you may want to change such as "boundaries.xml", but I will leave that for now.
