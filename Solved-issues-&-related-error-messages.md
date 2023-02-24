This is to serve as reminder of the little painful issues which creep back into the project as time goes on and the stack notes become so large we need to check list our processes.

### DATABASE_URL 
**Error**:

  something DATABASE_URL something

**Quick fix**:

  This is related to Luna's repo step 6 - [Backend Setup](https://github.com/luna-duclos/tla-waitlist#setup-and-run-the-backend)

**Context**:

  This specifically stems from use of SQLX in rust is a compiled language which means it needs all of the data ahead of time.  

  SQLX was not originally designed for this purpose with a compiled language, thus doesn't have the info it needs during compile time so it's designed as noted on front page of [SQLX](https://github.com/launchbadge/sqlx#compile-time-verification) repo to throw this error if you forget to put an environmental variable named `DATABASE_URL` with the correct format.

### Can't connect to local MySQL server through socket

└─# mysql  
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
                                                                                                                                                                                                       
└─# service mysql start
                                                                                                                                                                                                       
└─# mysql
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.32 MySQL Community Server - GPL

Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>

### ERROR 1046 (3D000): No database selected 

└─# mysql
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.32 MySQL Community Server - GPL

Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> INSERT INTO waitlist (name, is_open, is_archived) values ("TDF HQ", 0, 0);
ERROR 1046 (3D000): No database selected
mysql> use waitlist_m1rv;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed

### / Also waitlist not available

mysql> use waitlist_m1rv;

Database changed

mysql> INSERT INTO waitlist (name, is_open, is_archived) values ("TDF HQ", 0, 0);
Query OK, 1 row affected (0.08 sec)