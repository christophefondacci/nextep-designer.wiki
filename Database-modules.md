A database module allows you to logically organize your database models. This is a pure abstract notion which should typically reflects a ''business or technical module'' of your application. You can create as many modules as you need.

== Why using database modules ? ==

Database modules allow you to structure your application by defining logical modules of a database model. Thus, working with containers will allow you to use parts of your database model in several different applications.


For example, you might need to develop a "user" module data model to handle authorization, logging in, rights and provide a single-sign-on feature to one of your application. You might also need to develop a logging system which will log information into your production database. It would be a good idea to create a database module for such features so you will be able to reuse the exact same component in another application. This would save huge amount of time when designing new application and you will be able to capitalize your developments.


If you are familiar with ''modular'' architecture you might already have top-level application modules which need a corresponding data model to be present in your database to work properly. Some of these application modules will be shared between several applications (mostly low-level frameworks, but not only). If you map the frontiers of your application modules with frontiers of your database modules, you will be able to quickly deploy new applications, reusing your previous developments.


More, when your development team will grow, you will be able to affect some containers to team A and others to team B.


We advise you to think about a module organization which will match your business goals (maintenance, reuseability) before creating new components. NeXtep Designer will then provide you a high level of flexibility to maintain, deploy and manage the lifecycle of your components.

== Module characteristics ==

Database modules are version controlled like any other element handled by neXtep designer.

== Specific features available with modules ==

In addition to common features, you can perform some specific actions on database modules : 
* A module can be exported as a '''delivery''' and deployed through the [[neXtep installer]]
* A module can be merged : It is literally a ''merge'' of 2 different versions of a same modules. Merges are needed in an application lifecycle when you start to maintain several different versions in parallel. For example, as soon as you have a production release and a development release, you might need to perform merges if you have to publish a patch of your production release while developing a new release paralelly.
** Further information could be found in the [[Versioning considerations]] section
* A module can be re-used in many workspace. NeXtep handles component-oriented data models through the notion of module. You can therefore build new neXtep workspaces from the assembly of database module versions.