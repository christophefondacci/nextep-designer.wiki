This tutorial will learn you how to use version control features of neXtep to put your database models under version control.


== Tutorial requirements ==

This tutorial requires you to have neXtep designer installed and at least one workspace created with at least one module containing some database objects in it. If you do not have yet created a workspace, you could do so through the tutorial :
* [[Creating a new workspace from an existing database]]


== Open a neXtep workspace ==

''Skip this if you have already started neXtep designer on the workspace you want to work with''.

First you need to start neXtep on a non empty-workspace you created. You can do this by :
* starting the neXtep executable, logging in and selecting an existing workspace
* if neXtep is already started, you can switch the current workspace by going in the menu ''Workspace'' > ''Change workspace'' and selecting the workspace you want to open


== Getting started with versioning ==

Now you should be in the neXtep designer Integrated Development Environment. This is the place where you can work on your database structures. At the upper left, you will see the ''Version navigator'' view showing you the elements of your workspace. Note that these elements are in the neXtep version controlled repository and that all the operations you make here are made in the repository, not on your target database. You will see the workspace root node under which you will find version controlled elements (notice the version suffix at the right). You will typically see modules and your database structure elements as child elements of the module nodes, as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/versioning-navigator.png]]


Note that every element imported in the neXtep repository is automatically put under version control and you don't have to perform any action to associate it with a release number. As soon as an element is created or imported, you can commit it. The default release number of any newly created or imported element is 1.0.0.0.

To learn more about how version control can help you to work safely with your database developments, please read our dedicated wiki section :
* [[Why version control matters]]


=== Committing a module ===

In neXtep designer, committing a module is the action of locking its state and freezing a release. You can consider that committing a database module is like ''saving a snapshot'' or ''creating a baseline'' of its state at the moment you commit it. As a result, after a commit, all elements get locked. In other tutorials we will see how a committed release can be used as a base for incremental SQL generation but this is out of the scope right now.

You can only commit ''non committed'' elements. You can quickly distinguish committed elements (= locked) from non-committed elements from the ''Version Navigator'' view thanks to the style of their text and a decoration icon :
* Committed elements are displayed like this : [[File:Versioning-committedItem.png]]
* Non committed elements are displayed like this : [[File:Versioning-checkedOutItem.png]] 

To perform a commit, right click on a non-committed module node (a [[File:Versioning-moduleIcon.png]] node under the root node) and select ''Commit'' :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-commitModule.png]]



A confirmation dialog will come up to inform you what you are about to commit. As you can see in the confirmation dialog, committing a module implies committing any element of this module. The confirmation dialog is also your ''last call'' to change the release number of the module your are committing :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-commitConfirm.png]]



After this, you will see that the icons of all elements of your workspace got decorated with a lock, meaning that you could no longer modify '''the current release''' of the elements :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-commitLocked.png]]



You can now try to open any element of your workspace, you will see that everything is disabled, meaning that you cannot modify the current version. Trying to open an editor on a table would display an editor with all its controls disabled, as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Versioning-lockedTableEditor.png]]


''Note that you could also commit any element from the main toolbar. The element to commit would then be the current selection of your active view''



=== Checking-out an element ===

When you need to modify a committed element, the only option you have is to create a new version (also called release) of this element. This action is called a '''check-out'''. You can check-out any version-controlled element which is in a committed state.

To perform a check-out, right click on a committed element (any item with a release number and a lock decorator) and select ''Check-out''. For example, let's do it on the table on which we had opened an editor in the ''Commit'' section :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Versioning-checkOut.png]]



You will now see a new wizard dialog mysteriously called the ''Problem solver''. This kind of dialog will come up whenever you are trying to perform an action which requires one or several other actions to be done before you can proceed. This time, the wizard is telling you that you are trying to add a table to a ''locked'' module (that is to say a ''committed'' module) and that this module needs to be ''Checked-out'' (that is to say a new release of this module needs to be created). Note that there are several ways of performing an action in the neXtep environment, we could have done a ''Check-out'' on the database module first, and then right-clicked ''Add'' > ''Table'' which would not have fired the ''problem solver''... 

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-problemModuleLocked.png]]



Click finish to agree on creating a new module release, then you will be asked to define the release number. By default, neXtep will create a ''Patch'' release by incrementing the patch release fragment. Let's click Ok :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Reverse-moduleNewRelease.png]]



If you now look at the previsouly opened table editor, you can now observe that the table is no longer locked and everything became modifiable :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Versioning-tableEditorUnlocked.png]]

== What can I do now ? ==

Now that you're familiar with version control, you can explore neXtep database design features through the [[Altering your database model with neXtep]] tutorial.