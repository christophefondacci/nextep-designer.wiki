The neXtep designer IDE is built on top of a version control system. That means that every element you manipulate in the IDE is either a version controlled element or is a child of a version controlled element.

In this section, we will present you how you can interact with version control features in the IDE.

== Introducing NeXtep workspaces ==

The first concept to understand with neXtep is that you are always connected to a version control repository database and are working on it. If you are familiar with SVN / CVS concepts, you will find neXtep quite different because here you work dynamically on the repository. 

This approach has pros and cons : 
* One of the main benefit is that it is accessible very quickly to anyone : once neXtep is installed and repository is configured, a person of a team can have instant access to any existing database model, in any release, can connect to existing workspaces in a few seconds.
* One of the main drawback is that you cannot work on your database when disconnected from the neXtep repository database


In order to work on the repository, developments are organized by workspaces. These workspaces are public and stored in the repository itself, it is not a local copy (like SVN checkout) of a repository branch. An exact definition of a neXtep workspace would be :
* A set of version-controlled elements in a specific version


Therefore it represents a portion of the repository which constitutes a database application in a given release. It is called a ''work space'' because you can only work in the context of a workspace with neXtep. For example, if you need to import an existing database into neXtep, you would first need to create a new workspace where the contents can be imported. Once imported, this workspace would represent the database application you imported in the current version.

Each time you start neXtep designer, you will be prompted for a workspace (indeed, you need to specify on which component in which version you want to work) by the following dialog :

[[File:Version-workspaceSelection.png]] 


Once you defined the ''workspace'' (= the set of element versions you want to work on), neXtep designer will start using the specified workspace context.


== The version navigator ==

The version navigator is the main view of neXtep designer IDE where you can literally ''navigate'' through elements of a [[workspace]]. It is so called the ''version'' navigator because every element of the tree is under version control, except the root node which is your current workspace. The navigator presents you a hierarchy of workspace, modules and database entities of your current workspace. 
Here is an example of what the version navigator looks like :

[[File:Version-navigator-repo.png]]

You can easily know the status of any element by looking at its graphical appearance :


[[File:Version-commitedNode.png]]


This is the typical display of a version controlled element. From this display, we could learn the following :
* The element is locked because it has the [[File:lock.png]] decorator
* The element is committed because of the dark blue font colour
* The element current version number is : 1.0.2.20_1 because of the displayed version suffix


=== Modules ===

The version navigator integrates a notion which is at the frontier between database elements and repository organization : containers (also called database modules). Modules are represented by folder icons and are a mean to organize your data models into logical components.


[[File:Version-committedModule.png]]


More conceptually, from a versioning point of view, a module is :
* a container of version-controlled elements 
* a version-controlled element


We advise that '''every database element is placed in modules''' : While workspaces are meant to be a "temporary" space to work on specific element versions, modules are a long-term definition of a database structural component. 
Main aspects of modules include :
* Modules have a lifecycle : they are versioned and can be compared
* Modules are generable : you can generate DDL scripts from a module delta
* Modules are a delivery unit : this is the only notion you can deliver and install into a target database using neXtep deliveries / [[NeXtep installer]]
* Committed modules can be reused in any number of workspaces

To make it simpler and shorter, you can think that a database element located at the root of a workspace is only available in the scope of this workspace while moving this element into a module make it accessible in the whole repository and deployable.


== Version control actions ==

Interacting with version controlled elements is always available from the environment. You can access those controls from the main toolbar and from contextual menu. 

=== Toolbar actions ===

Depending on the current selection or current edited element, controls from the toolbar will become available or unavailable. Here is what these controls look like : 

[[File:Version-control-actions.png]]

These 3 buttons respectively represents : 
* The commit action
* The checkout action
* The undo-checkout action

The above snapshot shows the state of the toolbar when a checked-out element is currently selected.


=== Contextual actions ===

When you right-click on any item of the version navigator, you will see a contextual popup menu. Among the various actions of this menu you will find the version-control actions :

[[File:Version-navigator-contextual.png]]

These are the exact same actions as the ones from the toolbar. Selecting them will have the exact same behaviour as clicking on the equivalent toolbar controls.