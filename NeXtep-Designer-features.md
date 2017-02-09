This section details all features supported by neXtep designer.

== Feature overview ==

The following features are currently supported :
* Version control of database structural elements
* Support for Oracle, MySql, PostgreSql and DB2
* Reverse engineering of an existing database
* Repository synchronization to a target database
* Instant SQL generation (DDL) : from scratch or between any version delta
* Comparison of 2 versions of any element (SQL-based, property based, or side to side native editors) 
* Physical diagram modelization
* Modular data models
* Database deliveries generation
* Database deliveries installation with complete structure validation
* Dependencies management
* Merge of 2 versions of any component
* SQL editors : auto-completion, documentation hovers, hyper links
* SQL client to query any supported database
* Data set to handle lifecycle of reference data

== In-depth feature overview ==

Here we will take a look at what neXtep provides for every vendor it supports.

=== All vendors ===

The following elements are supported for all vendors :
* Table definition
* Primary key definition
* Foreign key definition
* View definition
* Trigger definition
* Stored procedure definition
* Index definition
* Data sets

=== Oracle ===

Oracle specific support includes :
* Table physical implementation definition
* Index physical implementation definition
* Sequence definition
* Partition definition
* Clustered tables definition (Index cluster only)
* Materialized views definition
* Materialized view logs definition
* Check constraints
* PL/SQL Packages
* PL/SQL procedures
* Stored java procedures
* User defined types and type bodies
* User defined collections

=== MySql ===

MySql specific support includes :
* Auto-incremented columns
* Enum datatypes
* Per-table storage engine definition
* Per-table charset definition
* Stored procedures and functions

=== Postgre Sql ===

PostgreSql specific support includes :
* Sequences
* Stored procedures / function including native procedures

=== DB2 ===

DB2 specific support includes :
* Sequences
* Synonyms