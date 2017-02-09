This section is a first start. Its purpose is to gather all developer reference information at a same place, accessible by all. Its contents will evolve over time. 

== NeXtep code organization ==

NeXtep designer is an Eclipse RCP product. As such, it consists in a stack of plugins which contributes to the environment. Every plugin is represented as an eclipse project. A special plugin is ''com.neXtep.Designer'' which is the top-level entry-point which defines the ''product''. 


In short, here is a rapid overview of the architecture :
* '''Core''' : core-level features and definitions such as types, controllers, references, dependency management, root level exception
* '''Vcs''' : Version control system - introduces the notion of versionable elements provides the corresponding beans and versioning services to play with version control. It also provides means of element comparisons, mergers. 
* '''Dbgm''' : database generic model - introduces the notion of database model elements (table, columns, indexes, etc.) in an common layer.
* '''Dbgm.''vendor''''' : database model vendor-specific extensions - provides vendor-specific database features / elements
* '''Sqlgen''' : SQL-related definitions - introduces SQL-based elements definition, helpers and services such as SQL scripts, stored procedure / functions / package implementations, SQL generators (transforming a model or a model delta into SQL).
* '''Sqlclient''' : the SQL client
* '''Synch''' : synchronization and reverse synchronization services
* '''Beng''' : Build engine - introduces the notion of neXtep deliveries, exportable packages, delivery dependencies


Every layer is split between UI and non-UI part. The non-UI part provides the model, the services, and will never rely on a UI interaction with the user while the UI part will provide editors, UI controllers, dialogs, wizards, command handlers and any user- related interaction. Typically the UI layer embeds feature of the non UI part and expose them to the user.

== Setting up a development environment ==


=== Configuring Eclipse ===

The current release neXtep is based on is Eclipse 3.6.1. For development, we advise you use the ''Eclipse for RCP and RAP Developers'' which will contain the appropriate tools and source code for properly debugging an RCP application. Download this distribution from http://www.eclipse.org/downloads/

==== SVN connector ====

Now you will need a SVN connector so that you will be able to checkout neXtep source code. Run eclipse and go into ''Help > Install new software...'' and :
* Add the following update site : http://subclipse.tigris.org/update_1.6.x
* Install the svn connector integration

==== Nebula composite table ====

NeXtep needs a specific SWT component (used in the problem wizard), called the Nebula composite table widget. If you don't have it, neXtep won't compile. The version of this component seems to be no longer available on the internet so we added the required jar to our SVN. You can checkout :

http://www.nextep-softwares.com/svn/neXtep-repo...able/branches/1.0.0/


And get the JAR, then install this JAR to your eclipse installation through your drop-ins folder of the eclipse install directory.

==== Apache derby plugin ====

NeXtep uses a derby database internally for some advanced features like data manipulation. You will therefore need the derby plugin. You can find derby's download here :
* http://archive.apache.org/dist/db/derby/db-derby-10.6.2.1/derby_core_plugin_10.6.2.999685.zip
* Alternately, you can download a later release http://db.apache.org/derby/derby_downloads.html#Latest+Official+Release (choose the derby_core_plugin)
* Installation instructions available here : http://db.apache.org/derby/integrate/plugin_howto.html
http://db.apache.org/derby/releases/release-10.6.2.1.cgi : 10.6.2.1 is the release used by neXtep, but using any later release will be fine. 



=== Checkout of neXtep sources ===


==== SVN Account ====

Anonymous checkout is granted on our SVN so you can freely checkout our code and inspect / modify it. You will need an account if you would like to commit changes. The first step if you would like to contribute is to first send us a patch file (through the forum for example), and then we will give you an account if you would like to contribute more.

You will then receive your private SVN credentials.

==== Checkout ====

You can checkout all plugins of the neXtep designer project by checkouting the following URL :
* http://www.nextep-softwares.com/svn/neXtep-repo/com.nextep.designer.ide/trunk

== Translating neXtep ==

If you are interested in translating the product you will find here all information you need.


=== Translating environment labels and messages ===

In order to translate labels and messages of the environment, you can have a look at the message files : they all end by "...Messages.properties" and "...Messages_fr.properties" and are located in the root package of every plugin. These files are the resource bundles used for translating labels and messages.
 

For example, you will find version control translations in the "com.neXtep.designer.vcs" plugin, source directory "src", and root package ''com.nextep.designer.vcs'' . Here you will find several properties files :
* VCSMessages.properties : the english default labels
* VCSMessages_fr.properties : the french translations
* VCSMessages_xx.properties : any other language translation


If you want to translate any label of this plugin, you only have to drop your message file with the proper language extension. Be careful of using an UTF-8 charset or to escape every special character by their unicode number.


=== Translating contributions ===

Contributions have a specific translation mechanism which takes advantage of the OSGi localization feature. For this reason, contribution translation are located in a distinct location. Typical labels which are registered as contributions :
* Menu labels and popup menus
* Tooltips on any command
* View names, perspective names
* Element type names


Translations are defined on a per-plugin basis, and located in the ''OSGI-INF/l10n'' folder as ''bundle.properties'' files. Using the same principle as mentionned above, you only have to drop your localized message file ''bundle_xx.properties'' (where ''xx'' is the language code you want to provide translations for) in the folder to provide new translations.


=== Plugin fragments === 

Another option to avoid being intrusive in the existing code and to smoothly plug your translation in neXtep is to provide plugin fragments for every plugin you want to translate. At the moment, we think it would be an overkill for what we need as it would generate tons of new plugin fragments containing only one or 2 files. Feel free to discuss on this topic in the neXtep forum.

== Adding support of new database vendor ==

You will find all information you need on how to add a new database vendor support in neXtep here :
* [[Adding support of a database vendor]]