This section explains you all the steps and requirements you need to work with neXtep Designer. It is designed for brand new users and you could skip this if you already have neXtep Designer installed and a neXtep source repository already configured.


== NeXtep Designer installation Demo ==

Check out the [[NeXtep Designer installation Demo]] to familiarize yourself with the installation process.


== Requirements ==

You need the following elements to be installed on your system to get neXtep Designer running :

=== Supported operating systems ===

NeXtep Designer is available for the following platforms :
* Windows (any version XP / Vista / Seven) : 32 and 64 bits
* Linux / GTK 32 and 64 bits
* MacOS X / Cocoa 32 and 64 bits

If you are running any other operating system, you won't be able to use neXtep Designer. We suggest you send a support request to administrator@nextep-softwares.com.

=== Java 1.6 ===
The best solution is that this JVM version is the default one, you can check this by executing :

<pre class="java">
java -version
</pre>

If the result is not 1.6.x or later, 2 options :
* Alter your PATH system variable so that the 1.6 JDK becomes your default
* Add the option -vm ''your_1.6_jvm_java_exe_binary_location'' on the command line following nextep. Under windows, this would give :
<pre>nextep.exe -vm c:\java\1.6\bin\java.exe</pre>

=== Access to a supported database ===
You need a database on which neXtep can deploy its version control repository. You therefore need to be able to connect to a database, supported database vendors are :
* Oracle (9i or later)
* MySQL (5 or later, should work with previous releases but not tested)
* PostgreSQL (8.2 or later, should work with previous releases but not tested)

You don't need a database server to be ''installed locally'' on your computer, you only need to ''have access to'' a database server on your network. Even if it is not required, we recommend that the database server is on your local network rather than on a distant server for performance reasons.

== Installing neXtep Designer ==

First, you need to download the product from neXtep software website :
* Download neXtep Designer latest public release from the download section: http://www.nextep-softwares.com/index.php/downloads

Note that you will need to register to proceed with the download. Once downloaded, unzip the downloaded archive into the directory of your choice. The extracted archive will be uncompressed in a subfolder called "nextep". You will then find a "neXtep" binary that will start the neXtep Designer environment. Don't start it right now since we first need to prepare a database user / schema for the neXtep repository.

=== Preparing a database schema ===

NeXtep Designer uses a database to store version information: the repository database. The deployment of this database is done automatically by neXtep Designer on an '''existing empty database schema''', since neXtep Designer does not handle database / user creation for security reasons.

The creation of the database & user depends on your database vendor :

==== Oracle ====

Go to the dedicated section for [[Oracle repository database configuration]] or ask your database administrator to give you connection details for a brand new user able to create its own objects (table, index).

==== MySQL ====

Go to the dedicated section for [[MySQL repository database configuration]] or ask your database administrator to give you connection details for a brand new user able to create its own objects (table, index).

==== PostgreSQL ====

Go to the dedicated section for [[PostgreSQL repository database configuration]] or ask your database administrator to give you connection details for a brand new user able to create its own objects (table, index).

==== DB2 ====

Go to the dedicated section for [[DB2 repository database configuration]] or ask your database administrator to give you connection details for a brand new user able to create its own objects (table, index).

=== First start of neXtep Designer ===

==== Repository database deployment ====

As soon as a dedicated database has been created, you are able to work with neXtep Designer. Run the neXtep binary located in the previously extracted neXtep folder. A new wizard dialog will come up :


[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-firstStart.png|alt=Install first start]]

Click ''Next'' to define your repository database connection settings. Enter all the settings to connect to the database you created in the former step. Note that you can check that your connection settings are valid thanks to the ''Test connection'' button :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-repoConnection.png]]


Click ''Finish''. If your connection settings are correct, a new wizard will inform you that '''No repository has been found'''. The installation of the repository database should start when you click ''Next'' (it will last for approximately 5 minutes depending on your database vendor) :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-repoInstall.png]]


Click ''Next'' after the end of the installation (when this button becomes enabled). It may take a little time since neXtep Designer will try to connect for the first time to the fresh repository and will check that everything is OK.

==== User creation ====

Any user connecting to the neXtep repository needs to be identified. Since you have just installed a new repository, you need to define at least one neXtep user in this repository. Click ''Add'' on the next dialog which lists existing users to create a new user. The following dialog will come up :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-userCreation.png]]


Fill-in the details and select the ''Admin'' right which will allow you to administrate neXtep users later on. Validate your new user : you will now be able to ''Finish'' the user creation dialog.

==== Logging in ====

Now you will see what appears each time you start neXtep Designer : the login page. Enter your login and password you defined for your neXtep user and click ''Connect'' :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-login.png]]


The following dialog will ask you to choose a workspace. Let's continue with the next tutorial to proceed with workspace creation.


== First start ==

neXtep is packaged and pushed to our download site each time a new major stable version is released. In addition we continuously provide bug fixes through our ''update site''. The first time you launch neXtep Designer we recommend to check if updates are available.

You can check out the [[NeXtep Designer update Demo]] to familiarize yourself with the update process.

For quick update on your first start, after logging in, select the only workspace on the list by double clicking it. When the workbench opens, go in the menu ''Software'' and click on ''Find software updates''. A dialog will come up with 2 options. Keep the default ''Find updates of the currently installed features'' :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-findUpdates.png]]


If no update is available, a message will be displayed and that would mean you are up to date. Otherwise, you will see a neXtep update to install. You need to select it and click ''Next'' :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-featureSelection.png]]


The next section let you review license information (GPL v3), you need to accept the terms if you want to proceed with the update and click ''Next'', as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-acceptLicense.png]]


Finally, the install wizard let you specify the location where updates are downloaded. Leave the default settings (which will place the update in your current installation) and click ''Finish'' :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-location.png]]


Now the updates will be fetched from our website, and afterwards a confirmation dialog will prompt you to validate the installation, click ''Install all'' as follows :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-featureVerif.png]]


Finally, you will be asked to restart neXtep Designer, click ''Yes'' :

[[https://github.com/christophefondacci/nextep-website/raw/gh-pages/wiki/Install-restartPrompt.png]]


You now have your product up to date with all the latest bug fixes and features available.