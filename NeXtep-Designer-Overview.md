NeXtep designer is an Integrated Development Environment for database developers. The main concept behind the product is to take advantage of versioning in order to compute the incremental SQL scripts you need to deliver your developments.

This project aims at building a development platform that provides all tools which a database developer needs while automating the tasks of generating the deliveries (= SQL resulting from a development).

To learn more about the problematic of delivering database updates, we invite you to read the [[Delivering database updates]] article which will present you our vision of best and worst practices.


== NeXtep version control repository ==

The version control repository is the place where every element managed by neXtep designer is stored. For those familiar with other version control implementations like SVN, this repository is the equivalent to a SVN repository. But while SVN (or CVS or GIT) is a file-based repository that perfectly fits application developments' needs, the neXtep repository is entity-based : it stores (and handles versions for) structured content like tables, indexes, views, synonyms, etc. instead of plain text files.


We implemented this repository for the specific needs of database developments : while an application can be built and packaged from its ''only'' set of source files, a database development is packaged depending on the <u>''state'' that the database had before this development</u>. Since versioning the database structure can provide information regarding these ''states'', neXtep designer uses its version control repository to generate the SQL scripts which can upgrade a given database ''state'' (or version) into another.

== NeXtep designer overview ==

=== ''Offline'' development ===

NeXtep designer allows you to work on an ''offline'' repository where every database structural element (tables, views, triggers, constraints, indexes, stored procedures, synonyms, storage information, etc.) is version controlled. This way neXtep natively manages all the various ''states'' your database has during the whole life of your application.

Knowing these states will allow neXtep to be able to compute the required SQL scripts which will be able to transform a given state into another (or, in other words, ''a given version N into a version N+1'').


We are talking about ''offline'' developments as you do not work directly on a development database. This approach brings several interesting features :
* You have a single place where all your database models are stored and version controlled. Every database developer can get any release of any database module and generate the model instantly, either for upgrading an existing database or for creating it from scratch.
* You can temporary break your data model without impacting the teams working on your development database
* You can focus your work on the model, neXtep will generate the resulting SQL scripts for you when needed
* You choose the time when you synchronize your developments with your development database
* You take control over the lifecycle of your database applications as neXtep will keep track of your development history



As a result, developing database models with neXtep designer implies the following use cases :

==== Fetching a database structure from an existing database ====

If you want to work on an existing database application, you will first start neXtep designer by capturing an existing ''application database''. The capture will be done by neXtep on your behalf by fetching the database structure and initialize the corresponding version controlled entities in the ''neXtep repository database'', as follows : 

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/UseCase-reverse.png]]

{| border="1" style="background-color:#eeeeee;" cellpadding="3"
|
Check out the '''[[NeXtep Designer reverse engineering Demo]]''' for a guided tour through the creation of a workspace from an existing database.
|}

==== Working ''offline'' with the neXtep repository ====

When you develop with neXtep Designer, you interact only with its ''repository database''. You never alter your development application database ''until you say so''. This is what we call ''offline development'' :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/UseCase-offlineDev.png]]

{| border="1" style="background-color:#eeeeee;" cellpadding="3"
|
Check out the '''[[NeXtep Designer getting started with offline development Demo]]''' to familiarize yourself with ''offline development'' using the neXtep repository.
|}

==== Synchronizing developments back to a development database ====

After you designed new features on your data model, you can [[Synchronize_your_workspace_with_an_existing_database|synchronize your changes]] back to your development ''application database'' so that ''applicative'' developers and/or testers can plug new features based on the new model updates. NeXtep provides a synchronization engine which can upgrade your existing database to make it in synch with your offline developments :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/UseCase-synchro.png]]

{| border="1" style="background-color:#eeeeee;" cellpadding="3"
|
Check out the '''[[NeXtep Designer getting started with synchronization Demo]]''' to familiarize yourself with the synchronization of a workspace with a development database.
|}

==== Generating the deliveries ====

Once you have finished all your developments, you will probably need to deliver them to a QA team for deployment / testing. NeXtep can generate a [[Delivering_database_updates#Understanding_database_deliveries|database delivery]] from a delta between 2 versions of a same database module. The delivery is a set of SQL files with a XML delivery descriptor :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/UseCase-deliveryExport.png]]

{| border="1" style="background-color:#eeeeee;" cellpadding="3"
|
Check out the '''[[NeXtep Designer package and deliver Demo]]''' for a guided tour through the generation of a database delivery from a neXtep workspace.
|}

==== Installing neXtep deliveries ====

When a neXtep delivery has been exported, you can send it to any distant server for deployment. Deploying a neXtep delivery can be done through the standalone ''neXtep installer'' on any remote server. The [[neXtep installer|neXtep installer]] is a lightweight Java program which can understand neXtep deliveries (by reading the included XML delivery descriptor), check requirements (for example that a previous release N is already properly installed before deploying N+1), deploy the SQL and check database structure before and after installation for validation.

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/UseCase-deliveryInstall.png]]