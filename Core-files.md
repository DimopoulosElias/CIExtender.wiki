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

![handler.py](uploads/5b435cf35b9cc973d2ae938ec0a3feb3/handler.py.png)

 *What is the "MySQLConn" in the PHP DB? Nothing. There is no meaning for a Database Connection in a PHP Code Injection. I just left it there in order to avoid misfunctions. Maybe in the feature I will check if I can remove it without issues.*

`lib/core/settings.py` :

![settings.py](uploads/1bc4ae5b7347ef30ab0b2a42b6bb69c7/settings.py.png)

`lib/core/dicts.py` and `lib/core/enums.py` :

![dicts_enums](uploads/44ca0912608a3a776d8ed8b001b3d266/dicts_enums.png)

The `lib/controller/checks.py` and `lib/techniques/blind/inference.py` have mostly additions regarding the "INFERENCE CHARS". 

Please note, that in the following picture, I have also used the PYTHON and SHELL "Databases". Apparently you can't perform check for those databases if you have not added them in the previous files, like we did with the PHP.

`lib/controller/checks.py`:

![checks.py1](uploads/2f64ec5fda0f5651f132453ae79e7f20/checks.py1.png)
![checks.py2](uploads/a87d89a5944fe2e971e3d595ddcf34ea/checks.py2.png)

And finally the `lib/techniques/blind/inference.py` . I am still working on this file, so changes may be required:

![inference.py](uploads/a28e49fc9dbbc8148bd60d5ebdc66d80/inference.py.PNG)

Finally the `lib/core/agent.py`:

![is_null](uploads/709728fde9146dd2da2a3fb853d3f151/is_null.PNG)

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