`DbLangPg` is a class containing a collection of methods for generating and/or transforming SQL / DML / DDL statements to be executed by a PostgreSQL server.

# Methods
## `normalizeSQL (sql)`
Returns the `sql` string with all comments stripped off and `?`s replaced with `$1`, `$2` and so on.

`?` occurring right after `::jsonb ` are not replaced (to let use [JSONB operators](https://www.postgresql.org/docs/current/functions-json.html)).
