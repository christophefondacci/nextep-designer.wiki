This section explains you all steps required to create a new database user (with appropriate privileges) that could be used by neXtep Designer to create and maintain the version control repository

== Creating a new Oracle user for neXtep ==
* Start ''SQL*Plus'' client :
<pre>
oracle@mydomain> sqlplus /nolog

SQL*Plus: Release 10.2.0.4.0 - Production on Mar. Mai 19 17:54:10 2009

Copyright (c) 1982, 2007, Oracle. All Rights Reserved.

SQL> 
</pre>
* Connect as ''sys'' with ''sysdba'' privileges to your target database :
<pre>
SQL> conn sys@ora10g as sysdba
Enter password:
Connected.
SQL> 
</pre>
* Create a new user / schema for neXtep connection (let's say ''nextep_repo'') :
<pre>
SQL> create user nextep_repo identified by nextep_repo temporary tablespace temp;

User created.

SQL>
</pre>
* Grant this user the appropriate privileges :
<pre>
SQL> grant connect, resource to nextep_repo;
</pre>