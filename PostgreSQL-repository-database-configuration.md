This section explains you all steps required to create a new database role (with appropriate privileges) and a new database that could be used by neXtep Designer to create and maintain the version control repository.

== Start PostgreSQL client ==

Use the PostgreSQL command-line client to connect to the database server instance on which you would like the neXtep version control repository to be deployed.

<pre>
> psql -U postgre
Welcome to psql, the PostgreSQL interactive terminal.

Type:  \copyright for distribution terms
       \h for help with SQL commands
       \? for help on internal slash commands
       \g or terminate with semicolon to execute query
       \q to quit

postgres=#
</pre>

== Create a new role ==

We will now create a new database role dedicated to neXtep Designer :
<pre>
postgres=# CREATE ROLE nextep LOGIN PASSWORD 'nextep' VALID UNTIL 'infinity';
CREATE ROLE
postgres=#
</pre>

== Create a new database ==

Now we will create the database on which the neXtep version control repository will be installed :
<pre>
postgres=# CREATE DATABASE nextep_repo WITH ENCODING='UTF8';
CREATE DATABASE
postgres=#
</pre>

== Granting our role ==

This is the final step, we need our previous role to be able to do everything on the ''nextep_repo'' database :
<pre>
postgres=# GRANT ALL ON DATABASE nextep_repo TO nextep;
GRANT
postgres=#
</pre>