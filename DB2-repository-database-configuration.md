This section explains you all steps required to create a new DB2 database that could be used by neXtep Designer to create and maintain the [[NeXtep_Designer_Overview#NeXtep_version_control_repository|version control repository]].

== Creating a DB2 database for neXtep ==

The DB2 database for neXtep repository needs to be created by issuing the following command in the ''db2'' command-line client :
<pre>
create database nextep using codeset UTF-8 territory fr pagesize 32768
</pre> 

Of course, feel free to specifiy your local territory. What is important here is the UTF-8 codeset and the pagesize. If you do not create the database with this command, you may experience problems during repository database creation.