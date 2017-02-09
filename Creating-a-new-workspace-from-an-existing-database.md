This tutorial will learn you how to create a neXtep workspace from an existing database. Note that in our snapshots we created an Oracle workspace but nothing is Oracle-specific here so you should use your favorite database vendor instead.


== NeXtep Designer reverse engineering Demo ==

Check out the [[NeXtep Designer reverse engineering Demo]] for a guided tour through the creation of a workspace from an existing database.


== Creating a new workspace ==

After you have logged in, you can see a workspace selection dialog which should look like this :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-workspaceSelection.png]]



Click on the ''Create a new workspace'' at the bottom right and you will see the new workspace creation wizard come up. A workspace is a "container" for elements you need to work with: everything you do with neXtep designer will be done in the context of a given workspace. Let's create a new workspace from ''Import structure from an existing database (Reverse engineering)'' by filling in the wizard as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-newWorkspace.png]]



And click next to proceed with database connection definition. This creation mode indicates that you want to fetch a database structure from an existing database connection and create neXtep version controlled elements from this structure. We now need to indicate the source database connection to extract the structure from. Fill-in the details of one of your existing connection :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-connectionDefinition.png]]



Then click ''Finish'' to start importing the database structure.



== Opening of the workbench ==

The neXtep environment will start and elements will start to be imported in this workspace. Immediately after the workbench has opened, you should see the following progress dialog reporting the import status :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-importRunning.png]]

Or you might be asked for the database password if you haven't specified to remember it. After the import process is complete, you can navigate in your captured database content from the ''Version Navigator'' view which contains the imported database structure :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-afterImport.png]]



== What can I do now ? ==

This tutorial is finished, now you have different options. We suggest you go on with the [[Getting started with version control]] tutorial to learn the basics of version control with neXtep designer.