In this section we will introduce the various kinds of synchronization available in neXtep designer. The ''synchronization'' is the operation which consists in publishing your changes to a target database or to import the changes from a database into the version-controlled repository. In the following sections, we will call ''source'' and ''target'' literally the source (which could be the current workspace or a database connection) and the target (which could be respectively a database connection or the current workspace) of this synchronization. 

Before we start, we will introduce the synchronization perspective, which is the common place where you will fall for any kind of synchronization. Once you understand how this perspective works, you will be able to perform any kind of synchronization very easily.

== The synchronization perspective ==

Any result of a synchronization invokes this specific perspective. Its purpose is to allow you to easily review the differences between your current workspace and another database's contents.

The perspective is basically structured in 3 main sections :
* The synchronization view on the left : it presents the compared elements and contains the synchronization commands
* The central editor part : this is the main section where comparators will be displayed
* The toolbar part at the bottom : you will have access to the console which shows you the progress of any execution of a SQL synchronization script

=== Synchronization navigator ===

The synchronization navigator view looks like :

[[File:Synch-navView.png]]

By default, you only see elements which have been identified as different between your workspace and the compared database. It shows a hierarchy of the elements which have been compared, organized by type (indexes, tables, etc.), and informs about the current action the synchronization needs to perform on each differing element :
* [[File:synch-add.png]] : Indicates that the element needs to be added to the target of the synchronization
* [[File:synch-diff.png]] : Indicates that the element exists in the source and the target but needs to be modified
* [[File:synch-remove.png]] : Indicates that the element should be dropped from the target 


On any element of the tree, you can :
* Exclude / include it from / to the current synchronization : either by clicking on the comparison icon or by right clicking and selecting either ''Exclude'' or ''Include''
* Show the comparison editor that will show the detailed comparison of source and target elements 

=== The synchronization toolbar ===

The toolbar appears on top of the navigation view and contains all actions you will need to interact with the synchronization process :
[[File:synch-toolbar.png]]

The first two buttons are a ''collapse all'' action which simply reduce the whole tree structure and the ''link with editor'' mode allowing to show any previsouly opened comparison editor associated with the currently selected item.

Then comes the synchronization commands :
* A first toggle show the synchronization mode which could be :
** [[File:synch-respositoryToDb.gif]] : indicates that current synchronization mode will try to adjust a target database to make it in synch with the current workspace. This mode is active when the toggle button is pushed. This is the default mode for every new synchronization you run.
** [[File:Synchronization-modeReverse.gif]] : indicates that the current synchronization mode will import elements from a database into the current workspace.
* The following [[File:synch-selectDependencies.gif]] toggle is the dependency selection mode : when pushed it means that when you select / unselect items from the tree it will also select / unselect any dependent element which needs to be imported as a dependency. For example, if there is one new table and one new index to synchronize, unselecting the table will unselect the index and selecting the index will select the table. This mode is activated by default and we advise to let it this way unless you experienced problems with the automatic selection mechanism.
* The [[File:synch-showEquals.png]] toggle command allows to show equal elements which are synched between the source and the target. By default, only differing elements will be shown and this command allows you to see everything which has been synchronized.
* The next action could contextually look [[File:synch-unselectAll.png]] or [[File:synch-selectAll.png]] and is a selection action allowing you to quickly unselect all element (i.e. remove all elements from the elements which will be synchronized when you ''execute'' the synchronization) or to quickly select all element.
* The next drop down button, looking [[File:synch-sqlComparison.png]] initially, is the current comparison mode. Several comparison mode are available :
** [[File:synch-sqlComparison.png]] : SQL-based comparison where the source SQL and the target SQL of the element are compared side to side. This is the default mode as we think this is the most efficient comparison method for structural synchronizations.
** [[File:synch-propsComparison.png]] : Property-based comparison where the properties tree of the source and target will be compared side to side. Sometimes this mode could be usefull as SQL will not always show all properties of an element (such as descriptions)
** [[File:synch-nativeComparison.png]] : Native editor comparison where the native editor of the 2 elements will be shown side to side. This mode has the drawback of not displaying any comparison information, the user has to compare the elements himself
** [[File:synch-dataComparison.png]] : A specific data comparator only available on data synchronizations, in which case this is the default comparator.

== The different synchronization modes ==

=== Repository to database structural synchronization ===

NeXtep designer is a database development environment, as opposed to a database client: that means you don't develop ''on-the-fly'' on a development database. Instead, you work in a version controlled repository where all your changes can be tracked and version controlled. As soon as an evolution is developed, you will need to deploy it to your development database (either locally or centralized, depending on how your environment is setup). We call this operation a synchronization.


Synchronization actions are available from the main toolbar of neXtep through the following button :
[[File:SynchDbSmall.png]]

You can also start a synchronization from the ''Connections explorer'' view by right-clicking on a connection and selecting ''Synchronize'' :

[[File:synch-connection.png]]


This action is always available so that you can decide to synchronize your repository at any time. When you click on the synchronization action, you may first be prompted for a connection to use (either if you have not yet defined any or if you have several), and then the process will start.

You will first see a dialog which informs you of the synchronization progress. The synchronization process performs the following actions :
* First it fetches the structure of the target database 
* Then it compares this structure with the current workspace contents
* It finally invokes the synchronization perspective to show you the results and offers you to interact with the synchronization engine.


=== Database to repository structural reverse synchronization ===

For some reasons (which may include that you prefer other client tools to develop some changes), you may need to integrate changes that you made directly on your development database back into the version control repository. Even though this is not the recommended way of using neXtep designer (since you may integrate undesired changes), the synchronization engine allows you to do this.

The reverse synchronization works exactly as a regular synchronization : you start a synchronization using the same [[File:SynchDbSmall.png]] action.

Once the synchronization perspective come up, you will have to change the synchronization mode from the toolbar of the synchronization view by selecting the [[File:Synchronization-modeReverse.gif]] toggle button:

[[File:Synchronization-toolbar.png]]


Clicking on this button will swap the source and the target of the current synchronization so that the current neXtep workspace becomes the target and the current database connection becomes the source.

As what you do when synchronizing, you can select / unselect any element of the synchronization by clicking on the left icon or right clicking and select ''Include'' or ''Exclude''. When you are done, you can run the reverse synchronization by clicking on [[File:Synchronization-execute.png]] which will fire the reverse import execution.


=== Repository to database data synchronization ===

Starting with release 1.0.5 of neXtep designer, you can synchronize the reference data between your repository and a target database. Data synchronization works exactly the same way regular synchronization works.

We distinguished these 2 kind of synchronization because data synchronization could be time consuming and there will be many situations where you will not need to synchronize your data. As with the structural synchronization, the data synchronization action is available from the toolbar, next to the structural synchronization action, and looks like [[File:synch-dataSynch.png]]

=== Database to repository reverse data synchronization ===

Like the structural synchronization, you can import data from a target database back into the repository through a reverse data synchronization