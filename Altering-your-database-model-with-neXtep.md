This tutorial will learn you how you can make changes on a database model with neXtep designer. We will see how we can add a table and how to alter an existing table by changing its primary key column.


# Tutorial requirements

To follow this tutorial you will need to have already created a neXtep workspace with a database module. If this is not the case, you can initialize such workspace by following any of these tutorials :
* [[Creating a new workspace from an existing database]]
* [[Creating a database model with the diagram editor]]

The model we are going to work with needs to have at least 2 tables with a foreign key constraint between them.


# Making our first structural change

We will work on a model which contains two tables : 
* the ''PARENT'' table which has a primary key defined on it
* the ''CHILD'' table which has a foreign key constraint that links it to the ''PARENT'' table

For the consistency of this tutorial with all others, we would need those tables to be in a committed database module. This is not strictly required by this tutorial (in which case you may not have to care about the version control related sections, like the problem solver or activity selection) but is important if you plan to follow other tutorials based on this one.

If you don't know how to commit an existing module, we invite you to follow the following short tutorial :
* [[Getting started with version control]]


## Opening a workspace

Let's start neXtep designer, log in, and open the existing neXtep workspace containing the model you want to alter with this tutorial.


## Adding a table

Let's add a new table to the model. To achieve this, you need to right click your database module, select ''Add'' and then ''Table'', as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-tableAddition.png]]



You will now see a new wizard dialog mysteriously called the ''Problem solver''. This kind of dialog will come up whenever you are trying to perform an action which requires one or several other actions to be done before you can proceed. This time, the wizard is telling you that you are trying to add a table to a ''locked'' module (that is to say a ''committed'' module) and that this module needs to be ''Checked out'' (that is to say a new release of this module needs to be created). Note that there are several ways of performing an action in the neXtep environment, we could have done a ''Check out'' on the database module first, and then right-clicked ''Add'' > ''Table'' which would not have fired the ''problem solver''... 

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-problemModuleLocked.png]]



Click finish to agree on creating a new module release, then you will be asked to define the release number. By default, neXtep will create a ''Patch'' release by incrementing the patch release fragment. Let's click Ok :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-moduleNewRelease.png]]



The module will be checked out and the table editor will immediately pop up to let you define your new table. Define the table as you want, only making sure you have an ID column for the purpose of our tutorial.

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-tableCreation.png]]



Click ''Finish'' and a new editor will be opened in the workbench containing your new table definition. Note that you will also be able to access this new table from the version navigator on the left. Remember that the new table exists ''nowhere yet''. Instead, we have only created a table definition in the neXtep repository. We will be able to generate this definition an unlimited number of times.



## Altering an existing table

Now we will also play a little bit with your existing model. Please remember that we are in a repository, changes will not be applied to your database until you say so. You can therefore continue safely with this tutorial.

So what we need now is a ''PARENT'' table which has at least one ''CHILD'' table (meaning which has a foreign key pointing to the parent table). Ideally, we would take a parent table which has one unique column as its primary key. In our sample database model, the so-called parent table is named ''PARENT'' and the child...''CHILD''.


The purpose of this change is to modify the primary key (PK) of a parent table. We will keep it simple by creating new table columns identical to the PK columns and switch the existing PK on the new columns. 


### Table check-out

The current table is locked since we have committed the parent database module with all its contents. Though we need a fresh new release. Right click on the table and select ''Check out'' as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-tableCheckout.png]]



An activity selection will come up, enter what you want in it or leave empty. The ''activity'' is a textual description of what you are working on that facilitates team work by connecting your technical modifications with a project-oriented task.


### Creating our new column

Now let's start creating the columns we need. Start by opening the table editor on the modified table (''PARENT'' in our example) by a right click / Open or simply by double clicking the table. Then we can add our new column : 
* Click the column addition icon at the top left of the table columns list
* Or right click the table from the ''Version navigator'' view and select ''Add'' > ''Column''

A new column will appear at the very end of the list. Adjust it so that it has the exact same properties as your existing PK column (''PARENT_ID'' in our example), except its name that we will set to ''NEW_PK_COL''. Here is what it looks like in our example :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-alteredTableEdition.png]]


### Switching the primary key

Now let's switch to the unique key tab of this table editor and select our existing primary key. In our example it has a single ''PARENT_ID'' column. Let's remove it by selecting it and clicking the '''Left''' arrow and add our new column ''NEW_PK_COL'' by double clicking it (or selecting it and clicking the right arrow). Here is what it should look like after the operation :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-alteredTablePKSwitch.png]]



# What can I do now?

Now we've finished with our database structure modifications. We have made 2 changes on our structure in release 1.0.0.1 :
* A new table creation
* An existing table modification :
** A column addition
** A PK modification


Now you can learn how to :
* [[Generate the SQL upgrade script from version information]]
* [[Synchronize your workspace with an existing database]]