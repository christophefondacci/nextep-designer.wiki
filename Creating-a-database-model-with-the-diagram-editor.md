In this tutorial you will learn how to create a new database model component from neXtep's graphical editor.

== Creating a new empty workspace ==

NeXtep can handle many different database applications which may or may not depend on each other. A workspace is litterally a development space where you can work on one or several database components. Since we are about to build a brand new model, we will start by creating a new empty workspace in which we will create our new database model.

Start neXtep designer and log in. In the workspace selection dialog, click on the ''Create a new workspace'' button at the bottom right. A workspace creation dialog will come up. Fill-in the name field, select the database vendor you want to work (this tutorial is vendor-neutral) with and click ''Finish'' since the ''Empty workspace'' is the default creation method. 

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-newWorkspace.png]]



The neXtep workbench will now open on this new empty workspace. The ''Version Navigator'' view at the upper left allows you to navigate between the components of your workspace. So far, you will only see the workspace root node which has the name you filled in.


== Creating a new module ==

{|class="wikitable"
|''If you only want to see diagraming features quickly, you may skip this module creation section and create the other elements from the workspace node rather than from the module''
|}

NeXtep designer handles modular database components which is a way of composing a database application from several database modules which can be maintained by different development teams. We will not digg into those principles here but for the compatibility with other tutorials we will start by creating a database module. 


Creating a database module is very simple, you got 2 options : 
* Click on the toolbar icon [[File:Diagram-newModuleIcon.png]]
* Right click on the workspace node from the ''Version Navigator'' view and select ''Add'' > ''Module'', as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-newModuleMenu.png]]



The new module creation wizard will come up. Fill-in the fields ''Name'' and ''Description'' as follows and click ''Finish''.

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-newModule.png]]

== Creating the diagram ==

To create a new diagram in the module we previously created, right click the module node and select ''Add'' > ''Diagram''. A new diagram will be named ''NEW_DIAGRAM'' and opened in the workbench. For now, the diagram is empty and you should only see a grid and a palette at the editor's right offering you a few tools for database design. There are only 3 tools available which should be enough for designing our data structures :
* ''Table'' : This tool creates table on the diagram
* ''Foreign key'' : This tool can connect 2 tables on the diagram via a foreign key constraint
* ''Unique key'' : this tool can add a unique key on any table of the diagram.

The palette might be reduced at the opening of the diagram editor, if so you can locate it at the very left of your editor and click on the arrow to expand it. Here is what the palette looks like :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-palette.png]]


=== Creating a new table ===

So let's start designing our database model. We will create a new table using the ''Table'' tool from the palette :
* Click on the ''Table'' tool in the palette
* Place your mouse in the diagram area 
* Click and drag the mouse to define the frontiers of your table representation
* Release the mouse button (note that if you do not drag your mouse a default size will be defined for your table representation)

The table editor wizard dialog will come up to let you define your table properties. Define the table as shown in the following screenshot :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-newTableWizard.png]] 


Now we will define a primary key for this table :
* Go in the ''Unique keys'' tab of the table editor
* Click on the [[File:Diagram-addIcon.png]] icon to add a new unique key
* The new unique key wizard dialog will come up to let you define the new unique key :
** By default, since it is your first unique key, the primary key flag will be checked
** Fill-in the name field and define the key columns as shown in the screenshot below
*** The columns list on the left shows you ''eligible'' columns : that is to say columns of the table which are not yet in the key
*** The columns list on the right shows you ''key columns'' : the columns which are part of the key

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-newUniqueKeyWizard.png]]



Click ''Finish'' on the unique key editor and then ''Finish'' on the table editor and you will see your new table on the diagram :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-firstTable.png]]



==== A few words about physical models ====

If you now look at the ''Version Navigator'' view, you will see that the ''PARENT'' table we created in the diagram really ''exists'' in your workspace : the table has been created in the neXtep repository, it is not only a diagram entity.

This is because neXtep diagrams are '''Physical models'''. Some consequences of this are :
* What you do in the diagram affects your model
* What you do in the model affects your diagram so that everything is always synched
* You don't have ''transformation'' steps to generate the model from a diagram

You could consider that the diagram editor is another way to work on your model : it is the visual representation of the workspace elements you added. Another representation is the version navigator nodes, and another is the editor. Everything is always synched : they are different ways of representing a same single element. We will see in another tutorial how to generate a diagram from an existing model in a few clicks.


==== A few words about version control ====

Diagrams have a lifecycle (that is to say versions) like any other element of the neXtep repository. Modifying a table which is part of a diagram does not imply modifying the diagram. A version of a diagram is only the visual organization of the elements of this diagram (position & size), nothing more.
 


=== Creating a child table ===

Now let's create another table that will be the ''child'', that is to say connected to the ''PARENT'' table through a foreign key constraint. The table creation is the same as for the parent :
* Select the ''Table'' tool in the palette
* Select the region of the diagram where you want the table to appear by clicking / dragging / releasing the mouse.
* A table creation wizard will come up another time

Let's define the child table by filling the fields as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-childTable.png]]


You may have noticed a ''Foreign keys'' tab in the table editor : this is one way to create foreign keys (just as we did for the primary key). But to demonstrate the diagramming features we will not use it right now so simply click ''Finish'' to create the table. You should now have two tables in your diagram : the ''PARENT'' and the ''CHILD''.


=== Creating a foreign key ===

We will now connect our two tables via a foreign key constraint using the diagram editor. To achieve this we will use the foreign key tool from the palette :
* Select the ''Foreign key'' tool in the palette
* If you drag your mouse on the diagram you will notice a little ''plug'' icon next to your mouse pointer. Depending on where you place your mouse you will see a ''forbidden'' icon as well :
** This information indicates you what is allowed and what is not
** Moving your mouse over one of the 2 tables will make the ''forbidden'' icon disappear and moving it somewhere else displays it


Now to create the foreign key we need to :
* click on the ''CHILD'' table as this is the one on which we want to create the foreign key. you will now see a line attached to your mouse starting from the ''CHILD'' table
* click on the ''PARENT'' table as this is the parent of our foreign key constraint

Immediately after clicking on the ''PARENT'' table you will see a foreign key creation wizard pre-filled with the tables you selected, as shown by the following screenshot :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-foreignKeyWizard.png]]



As you can see in the columns table at the bottom of the wizard, we need to specify a column that matches our remote primary key column ''PAR_ID'' from our ''PARENT'' table. So far, since no column named ''PAR_ID'' exists in the ''CHILD'' table, an error message says that the column is yet ''unmatched''. Since we haven't created such column on the ''CHILD'' table, we will ask neXtep to create it for us :
* Click on the button ''Generate unmapped columns''

A confirmation dialog will come up to indicate that you are about to alter the definition of the ''CHILD'' table :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-confirmColumnCreation.png]]


Confirm the action and you will now see that we now have matched our columns with the remote primary key columns and that the ''Finish'' button becomes available :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-matchingColumns.png]]



Click ''Finish'' to proceed with the foreign key creation. You will now see that the tables are now connected by a foreign key constraint on your diagram :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Diagram-diagramWithFK.png]]



== What can I do now ? ==

As we mentioned earlier, all elements that you created with the diagram editors are now part of your model. And the model we created is the one we use for our other tutorials, so now you could continue with the following tutorials :
* [[Getting started with version control]]
* [[Altering your database model with neXtep]]