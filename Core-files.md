## Core Files/lib

Main files which need changes: 


`lib/controller/handler.py`

`lib/core/dicts.py`

`lib/core/enums.py`

`lib/core/settings.py`

`lib/controller/checks.py`

`lib/techniques/blind/inference.py`  

`lib/core/agent.py`

In these files we have to add our new Database and let SQLMap know about its existence. 

Moreover, here we handle the differences between the "INFERENCE CHARS" of the different Databases. These changes are needed because we use non-SQL "Databases" and there are differences in the mathematical symbols (e.g "=" vs "==")

I believe that it is better to present the changes with a diffs:

`lib/controller/handler.py`:

![handler.py](https://github.com/DimopoulosElias/CIExtender/blob/Dev/WikiImages/handler.py.png)

 *What is the "MySQLConn" in the PHP DB? Nothing. There is no meaning for a Database Connection in a PHP Code Injection. I just left it there in order to avoid misfunctions. Maybe in the feature I will check if I can remove it without issues.*

`lib/core/settings.py` :

![settings.py](https://github.com/DimopoulosElias/CIExtender/blob/Dev/WikiImages/settings.py.png)

`lib/core/dicts.py` and `lib/core/enums.py` :

![dicts_enums](https://github.com/DimopoulosElias/CIExtender/blob/Dev/WikiImages/dicts_enums.png)

The `lib/controller/checks.py` and `lib/techniques/blind/inference.py` have mostly additions regarding the "INFERENCE CHARS". 

Please note, that in the following picture, I have also used the PYTHON and SHELL "Databases". Apparently you can't perform check for those databases if you have not added them in the previous files, like we did with the PHP.

`lib/controller/checks.py`:

![check.py1](https://github.com/DimopoulosElias/CIExtender/blob/Dev/WikiImages/checks.py1.png)
![checks.py2](https://github.com/DimopoulosElias/CIExtender/blob/Dev/WikiImages/checks.py2.png)

And finally the `lib/techniques/blind/inference.py` . I am still working on this file, so changes may be required:

![inference.py](https://github.com/DimopoulosElias/CIExtender/blob/Dev/WikiImages/inference.py.png)

Finally the `lib/core/agent.py`:

![is_null](https://github.com/DimopoulosElias/CIExtender/blob/Dev/WikiImages/is_null.png)

Do you remember the note you (didn't) took when you were (not) reading the "queries.xml" section? The is_null in PHP needs two arguments and SQLMap uses the "old school" format, so only one is allowed. 

I could not do
```
<isnull query="is_null(%s)?0:%s"/>
```
because of the 

```php
nulledCastedField = rootQuery.isnull.query % nulledCastedField
```

So I had to add support with

```php
nulledCastedField = rootQuery.isnull.query.format(nulledCastedField)
```

and use the query:

```
<isnull query="is_null({0})?0:{0}"/>
```

If you use queries which need more arguments or the arguments are going to be used in a different order than the ones which already being used for the SQL Injections, you will have to make the proper fixes.