This tutorial will learn you how you can quickly generate the SQL script from the difference between 2 versions of any element of the neXtep repository.


# Tutorial requirements

This tutorial assumes :
* You already created a workspace with a database module, if not go to any of this tutorial :
** [[Creating a new workspace from an existing database]]
** [[Creating a database model with the diagram editor]]
* You have committed this database module and have made a new release with some changes, if not you can follow these tutorials :
** [[Getting started with version control]]
** [[Altering your database model with neXtep]]


# Generating the changes

So far we worked on the database structure to make our modifications, but the result of any database development is always a SQL script that you can deploy to your target ''production'' database. The resulting SQL is your delivery : the chain of commands that altogether can transform a given state of a database into another one. This is where neXtep designer will help you a lot : the SQL is generated for you from the releases of your database components.

There are several ways of generating the SQL corresponding to a given delta. In this tutorial we will only see the basic ones.


## Generating a SQL release delta

Any element of the neXtep workbench is under version control, or is a child of a version controlled element. At the same time, most of the elements managed by neXtep represent database structural objects. NeXtep offers you a way to generate your SQL scripts from versioning information. You can therefore generate the resulting scripts of our modifications by :
* Right clicking on the versioned module
* Selecting the ''Show SQL source'' option
** Incremental

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-showSqlDelta.png]]


You will then be asked for the source release to generate the SQL from (since neXtep assumes that the target release is your current workspace release). Select the previous committed release (which is the state of the database we imported through the workspace reverse creation wizard) as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-previousReleaseSelection.png]]


After selecting the release from which you want to generate the SQL, you will see a SQL editor come up with the content of the SQL which is able to upgrade release 1.0.0.0 to release 1.0.0.1 :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-generatedSql.png]]


## Analyzing the SQL output

Let's take 2 minutes to look at what neXtep generated for us. You can notice that we have a foreign key drop statement and a foreign key creation statement. In our tutorial scenario we haven't changed anything related to a foreign key.

These statements are collateral damages of the modifications we made. In the context of our database module, dropping and recreating the foreign key had been required in order for our primary key to be altered. In other words, neXtep always handles dependencies and is able to detect any dependency which could prevent a statement from being authorized when run on the database server. In our situation, neXtep detect that a foreign key depends on the primary key that we changed and generates some SQL for it to make the whole operation possible.


### A little bit deeper

Also note that neXtep understands modular database models and therefore works by scopes. To see this in action, let's execute the same "SQL generation" scenario on the table on which we changed the primary key (''PARENT'' in our example), instead of generating the full '''module''' release SQL delta. So right-click on the table (''PARENT'' in our example) and select ''Show SQL source'' > ''Incremental'' and choose the previous version.

You will see something similar to :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-generatedTableSql.png]]


This time, you only see the SQL corresponding to the actions you made on the table :
* A primary key is dropped / recreated (''corresponding to the primary key column change'')
* A new column is added 


So why is there a difference ? Because of the generation scope :
* Generating from a module release increment considers everything ''contained'' in the module. In our example, we therefore consider ''PARENT'', ''CHILD'' and ''TUTORIAL_TABLE'' tables and all indexes. In this scope, ''CHILD'' depends on ''PARENT'' and modifying the ''PARENT'' table may impact (temporarily) ''CHILD''.
* Generating from a table release increment '''only considers the table itself''' : ''PARENT''. In this scope there is only the ''PARENT'' table and no other object, so no dependency at all. When generating the primary key change, there is therefore nothing else than the primary key to care about because the SQL generator does not ''know'' about the existence of the ''CHILD'' table.



# What can I do now?

Now that you have learnt how to generate a SQL delta resulting from the difference of 2 repository versions, you can learn how to [[Synchronize your workspace with an existing database]].