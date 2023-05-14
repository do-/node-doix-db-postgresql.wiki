`DbLangPg` is a class containing a collection of methods for generating/transforming SQL statements to be executed by a PostgreSQL server.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLangPg` or its descendant is available as `.lang` property of each [DbPoolPg](DbPoolPg) and [DbClientPg](DbClientPg) object.

# Constants
`DbLangPg.MAP_TYPE_ID_2_NAME` is the reverse PostgreSQL type map loaded from [pg-types](https://github.com/brianc/node-pg-types/blob/master/lib/builtins.js).

# Methods
## `toParamsSql (query)`
An overloaded version of [DbQuery.toParamsSql](https://github.com/do-/node-doix-db/wiki/DbQuery#toparamssql-) that honors `query.options.limit` and `query.options.offset`.

## `addLimitOffset ([...params, sql], limit, offset = 0)`
For given `[...params, sql]` array, `limit` and `offset` values:
* pops `sql`, 
* pushes `limit` and `offset` into `params` 
* and repushes there appends `sql` with `LIMIT ? OFFSET ?` appended.

## `normalizeSQL (sql)`
Returns the `sql` string with all comments stripped off and `?`s replaced with `$1`, `$2` and so on.

`?` occurring right after `::jsonb ` are not replaced (to let use [JSONB operators](https://www.postgresql.org/docs/current/functions-json.html)).

## `genCopyFromSql` 
For a given [DbRelation](DbRelation) `name`, its `columns` list and a bag of `options`, returns the [`COPY t (c1, c2... cn) FROM STDIN WITH (...)`](https://www.postgresql.org/docs/current/sql-copy.html) statement source.

## `genCopyFromSqlOptions` 
For a given bag of `options`, returns the `WITH (...)` clause to be used by `genCopyFromSql`. For an empty object, returns a zero length string.

## `genCopyFromSqlOption` 
For a given option `name` (in upper case) and the corresponding `value`, returns the string representation of `value` good to be used by `genCopyFromSqlOptions`.

## `genUpsertParamsSql` 
For a given [DbRelation](DbRelation) `name`, the `data` object representing a single record and the `{key: [...]}` option, returns an array or parameters followed by an `INSERT INTO ... (f1, f2, ... fn) VALUES (?, ?,... ?) ON CONFLICT (${key}) DO UPDATE SET f1=EXCLUDED.f1,f2=EXCLUDED.f2,...fn=EXCLUDED.fn` SQL string.

This is the base [genInsertParamsSql](https://github.com/do-/node-doix-db/wiki/DbLang#geninsertparamssql) method with the addition of `ON CONFLICT` clause to implement the [upsert](upsert) operation.

## `genDDL ()`
Implements the DDL script [generation](https://github.com/do-/node-doix-db/wiki/DbLang#genddl-) for [DbMigrationPlan](https://github.com/do-/node-doix-db/wiki/DbMigrationPlan).

## `genSelectColumnsSql ()`
Returns the SQL used by [getStreamOfExistingTables](getStreamOfExistingTables). As of now, it is a getter for a constant string.