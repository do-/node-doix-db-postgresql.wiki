`DbLangPg` is a class containing a collection of methods for generating/transforming SQL/DML/ DDL statements to be executed by a PostgreSQL server.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLangPg` or its descendant is available as `.lang` property of each [DbPoolPg](DbPoolPg) and [DbClientPg](DbClientPg) object.

# Methods
## `normalizeSQL (sql)`
Returns the `sql` string with all comments stripped off and `?`s replaced with `$1`, `$2` and so on.

`?` occurring right after `::jsonb ` are not replaced (to let use [JSONB operators](https://www.postgresql.org/docs/current/functions-json.html)).
