This section explains you all steps required to create a new database user (with appropriate privileges) that could be used by neXtep Designer to create and maintain the version control repository.

== Start MySQL client ==

Use the MySQL command-line client to connect to the database server instance on which you would like the neXtep version control repository to be deployed.

<pre>
> mysql -uroot -p
Enter password: ***********
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 357
Server version: 5.1.41 MySQL Community Server (GPL)

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
</pre>

== Create a new user ==

We will now create a new database user dedicated to neXtep Designer :
<pre>
mysql> create user nextep_user identified by "nextep_user";
Query OK, 0 rows affected (0.20 sec)

mysql>
</pre>

== Create a new database ==

Now we will create the database on which the neXtep version control repository will be installed :
<pre>
mysql> create database nextep_repo character set utf8;
Query OK, 1 row affected (0.03 sec)

mysql>
</pre>

== Granting our user ==

This is the final step, we need our previous user to be able to do everything on the ''nextep_repo'' database :
<pre>
mysql> grant all on nextep_repo.* to nextep_user@'%';
Query OK, 0 rows affected (0.00 sec)

mysql>
</pre>

To retrieve the code of stored procedures and functions, the ''nextep_user'' user must be able to read in the default ''mysql'' database :
<pre>
mysql> grant select on mysql.* to nextep_user@'%';
Query OK, 0 rows affected (0.00 sec)

mysql>
</pre>

== Storage engine considerations ==

For real-world development environments, we recommend that you use the ''InnoDB'' storage engine for the neXtep version control repository, as the default ''MyISAM'' storage engine does not provide transaction-safe tables.

Because neXtep repository creation scripts are generic, they do not explicitly define a storage engine for the tables it creates. We therefore advise you to check that ''InnoDB'' is your default storage engine by typing :
<pre>
mysql> show variables like '%storage%';
+----------------+--------+
| Variable_name  | Value  |
+----------------+--------+
| storage_engine | InnoDB |
+----------------+--------+
1 row in set (0.00 sec)

mysql> 
</pre>

If the result is not ''InnoDB'', you can add the following line to your my.cnf configuration file :
<pre>
default-storage-engine=InnoDB
</pre>

And restart the MySQL server.