Welcome to the oracle-dul-prm wiki!


Oracle-DUL a database scavenger tool

Sometimes something goes really wrong with a database or a filesystem, and suddenly the precious data can no longer be found, it looks gone. In most cases standard recovery procedures will solve the problem. In rare cases recovery also fails and all that is left are the broken damaged pieces. What most people do not realize is that the database or the filesystem is typically not wiped out, it is inaccessible, but most data is unharmed. DUL is a tool that is able to retrieve the remaining data from the smallest snippets that are still available. The smallest element accepted is an Oracle database block. It can work with corrupted files systems, ASM disk groups, parts of datafiles, it will use the dictionary if usable for DUL (even an older backup of the dictionary works most data is relative static). Most Oracle features supported. There is also functionality to mine damaged exp and expdp dumpfiles

There is a good introduction to PRM-DUL on the front page of the site that includes a list of all of the features supported. It works with Oracle 8,8i,9i and 10g, the dictionary can be recreated, missing SYSTEM tablespaces can be dealt with, most data types are covered, whole tablespaces can be recovered, pl/sql, most major platforms are supported, chained, migrated rows, trailing NULL's and partitioned tables are supported.


