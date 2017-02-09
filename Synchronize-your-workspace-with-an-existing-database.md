This tutorial will learn you how to synchronize the state of your current workspace with an existing database connection.


# Tutorial requirements

In order to follow this tutorial you will need an existing neXtep workspace with some content in it, which you could have created through :
* [[Creating a new workspace from an existing database]]
* or through [[Creating a database model with the diagram editor]]

You will also need a database connection defined. You will already have a connection defined if you've imported the content of an existing database, but not if you have started with a brand new model in which case you can go to [[Create and manage database connections]].


# Synchronizing developments back to your database

So far we worked only on the version control repository. Even the SQL script we generated has only been created from repostiory information. But there are many cases where you will need to publish your modifications to a development database so that everyone will be able to work with your changes. This is the purpose of the neXtep ''Synchronization'' engine.

{|class="wikitable"
|'''Please note : ''' Synchronization is only designed for development environment. We have not built the synchronization engine to synchronize the neXtep repository with a production or even preproduction database and we clearly do not recommend to do so. Packaging your developments for a test, preproduction or production database will be made possible through the neXtep ''Delivery'' mechanism and the ''installer''.
|}


## Running the synchronization

If you followed the [[Creating a new workspace from an existing database]] tutorial you have created your workspace from the ''Reverse engineering'' mode and should already have a database connection defined. Otherwise, neXtep may ask you to create a new database connection at the very beginning of the synchronization.


To start the synchronization with a development database, select the icon [[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-synchroIcon.png]] located on the main toolbar of neXtep designer. The synchronization should start. Click ''OK'' when you are asked that you will be redirected on a new perspective.

Please note that running the synchronization will not yet alter anything to your target database. It will only analyze your database structure in order to compare it with your current workspace contents. The result will be shown to you so that you can review :
* The differences between any element
* The resulting SQL script whose purpose is to alter your database so that it will match your current workspace

You will then have to decide whether or not you want to submit this script to the database.
 

After clicking on the [[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-synchroIcon.png]] synchronization command, the following screen will come up :
[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-synchroPerspective.png]]

On the left hand side of the workbench are listed the differences between the neXtep repository and your target database. You can select or unselect any element to include / exclude it from the generation.