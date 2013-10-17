Sadly, although there is a standard for SQL, different databases do not always agree with the standard. As such, part of the goal of ElSql is to provide a very thin veneer over some of the key differences that affect developers. The goal is not to provide a general database abstraction layer.

Database differences
--------------------

The database, and its differences, is encapsulated in the `ElSqlConfig` class.

Each instance has a name, such as `Postgres`, `HSQL`, or `MySql`. It also has methods that provide the rest of ElSql the ability to manage differences in the `LIKE` syntax and how to do paging.

If a piece of SQL that must be generated is even more different, then the `.elsql` file can be supplemented with a database specific one. If the main filename is `FooBar.elsql`, then the override file for a database with the name `SuperDB` would be `FooBar-SuperDB.elsql`. With this mechanism, the differences between databases can be limited and managed.

Support for a selection of databases is provided and more can be added by subclassing. The supported databases are:

* Default (basic ANSI SQL)
* Postgres (as per ANSI)
* HSQL (escapes the LIKE clause)
* MySql (changes FETCH-OFFSET to LIMIT-OFFSET)
* SqlServer2008 (uses different paging approach)
* Vertica (as per ANSI)
* Oracle (uses different paging approach)

See the [source code](https://github.com/OpenGamma/ElSql/blob/master/src/main/java/com/opengamma/elsql/ElSqlConfig.java#L8) for more info.

---

[Home](Home)