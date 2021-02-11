## Generic Plugins

Location: `plugins/generic/`

These are the generic plugins of the SQLMap. 

Imagine that generic plugins do the following:

```
                                                        +---------+         +------------------------------------------------------------------+
                        +------------------+----------> |If MySQL +-------> | plugins/dbms/mysql/filesystem.py :read file implementation       |
                        |                  |            +---------+         +------------------------------------------------------------------+
--file-read +---------->+ Generic Plugins  +----------> |If MSSQL +-------> | plugins/dbms/mssqlserver/filesystem.py :read file implementation |
                        |                  |            +---------+         +------------------------------------------------------------------+
                        +------------------+----------> |If PHP   +-------> | plugins/dbms/php/filesystem.py :read file implementation         |
                                                        +---------+         +------------------------------------------------------------------+


```

Let's see a code example to better understand it:

File: ```/plugins/generic/filesystem.py```

```php
    def readFile(self, remoteFile):
        localFilePaths = []

        self.checkDbmsOs()

        for remoteFile in remoteFile.split(','):
            fileContent = None
            kb.fileReadMode = True

            if conf.direct or isStackingAvailable():
                if isStackingAvailable():
                    debugMsg = "going to read the file with stacked query SQL "
                    debugMsg += "injection technique"
                    logger.debug(debugMsg)

                fileContent = self.stackedReadFile(remoteFile)
            elif Backend.isDbms(DBMS.MYSQL):
                debugMsg = "going to read the file with a non-stacked query "
                debugMsg += "SQL injection technique"
                logger.debug(debugMsg)

                fileContent = self.nonStackedReadFile(remoteFile)
            elif Backend.isDbms(DBMS.PHP):
                debugMsg = "going to read the file with "
                debugMsg += "PHP injection technique"
                logger.debug(debugMsg)

                fileContent = self.stackedReadFile(remoteFile)
            else:
                errMsg = "none of the SQL injection techniques detected can "
                errMsg += "be used to read files from the underlying file "
                errMsg += "system of the back-end %s server" % Backend.getDbms()
                logger.error(errMsg)

                fileContent = None
```

Or another piece of code, which is being used in order to check the file length:

```php
    def _checkFileLength(self, localFile, remoteFile, fileRead=False):
        if Backend.isDbms(DBMS.MYSQL):
            lengthQuery = "LENGTH(LOAD_FILE('%s'))" % remoteFile

        elif Backend.isDbms(DBMS.PGSQL) and not fileRead:
            lengthQuery = "SELECT SUM(LENGTH(data)) FROM pg_largeobject WHERE loid=%d" % self.oid

        elif Backend.isDbms(DBMS.MSSQL):
            self.createSupportTbl(self.fileTblName, self.tblField, "VARBINARY(MAX)")
            inject.goStacked("INSERT INTO %s(%s) SELECT %s FROM OPENROWSET(BULK '%s', SINGLE_BLOB) AS %s(%s)" % (self.fileTblName, self.tblField, self.tblField, remoteFile, self.fileTblName, self.tblField))

            lengthQuery = "SELECT DATALENGTH(%s) FROM %s" % (self.tblField, self.fileTblName)

        elif Backend.isDbms(DBMS.PHP):
            lengthQuery = "strlen(file_get_contents(\"%s\"))" % remoteFile

```

In the second snippet, as you can see it does not call a function from the ```plugins/dbms/*/``` , but instead it defines the different payloads for each Database.


Like I said this is not a full "how to add a new database". I just try to share as much as I can and you will have to deep dive on your own.