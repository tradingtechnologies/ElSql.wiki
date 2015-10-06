ElSql was built as part of [OpenGamma](https://github.com/OpenGamma/OG-Platform), the open source platform for financial analytics. As such, there is lots of available open source code to learn from.

## Insert example
This example looks at the insertion of a document into two tables in the database.

* the [elsql file](https://github.com/OpenGamma/OG-Platform/blob/dev/v1.1.x/projects/OG-MasterDB/src/com/opengamma/masterdb/holiday/DbHolidayMaster.elsql#L206) focussing on the insert section
* the [source code](https://github.com/OpenGamma/OG-Platform/blob/dev/v1.1.x/projects/OG-MasterDB/src/com/opengamma/masterdb/holiday/DbHolidayMaster.java#L214) that uses the file

The named blocks being used are "Insert" and "InsertDate". The basic SQL in those blocks should be simple enough to understand as there are no special embedded tags.

The source code sets up the [SqlParameterSource](http://docs.spring.io/spring-framework/docs/4.2.x/javadoc-api/org/springframework/jdbc/core/namedparam/SqlParameterSource.html) and then calls `getElSqlBundle().getSql("Insert", docArgs);` to obtain the named block of SQL. This is then simply used as SQL to pass to Spring's [NamedParameterJdbcTemplate](http://docs.spring.io/spring-framework/docs/4.2.x/javadoc-api/org/springframework/jdbc/core/namedparam/NamedParameterJdbcTemplate.html).

---

[Home](Home)
