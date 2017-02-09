== Definition ==

A workspace is a set of elements in a given version.

Over time, your neXtep repository will contain many database applications composed of many ''database modules'', each of them having many versions : some already deployed, some are the production data models, some are in testing phaze, some are under developments, etc.. 

A workspace is a space where you define the set of elements you need to work on. It is a subset of the repository consisting in a ''view'' of database modules in specific versions. You might have as many workspaces as you need.

{|class="wikitable"
|'''They are simply an abstract, logical representation of a database structure in a given version'''
|}

Initially, there is only one empty workspace in the repository. This workspace is useful for maintenance, administration, or specific maintenance on the environment. You will never be able to remove this specific view.


== Use case : patching a delivered deployment ==

Here is a quick overview of a common use case : 
* You have developed a data model
* You delivered this data model in version 1 to a production environment
* You are working on version 2 of this data model to support new features of your application
* On of your client who is using your application in version 1 has a critical bug which implies a fix

=== Initial workspace configuration ===

You have developed your application from scratch in a single workspace. As long as no problem is raised on the versions of your database models, you will always work in this single workspace.

=== A bug is raised ===

You are developing version 2 but a bug is raised on version 1 and you need to provide a patch on the database model for it. In this situation you will need to create a new workspace based on version 1. 

This new workspace will allow you to place yourself in the context of version 1 where you will be able to develop the fix. Once the fix is developed you will be able to deliver it.

=== Continuing the developments of version 2 ===

After you delivered the fix, you can resume your work on version 2 by switching back to your initial ''development workspace''.


== Creating workspaces ==

There are tutorials which can demonstrate how you can create workspaces :
* [[Creating a new workspace from an existing database]]