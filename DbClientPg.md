`DbClientPg` is a thin wrapper above the native PostgreSQL [client](https://node-postgres.com/apis/client) designed for using in `doix` [Job](https://github.com/do-/node-doix/wiki/Job)s.

Instances are created by [DbPoolPg](DbPoolPg) objects, part of [Application](https://github.com/do-/node-doix/wiki/Application). Application developers should never instantiate those objects directly. 

# Properties
| Name | Description
| ---- | ---------- |
| `uuid` | The unique ID of this client, mainly for logging purposes
| `raw` | The [pg.Client](https://node-postgres.com/apis/client) instance used by this wrapper

# Events
| Name | Payload | Description
| ---- | ---|---------- |
| `start` | `{sql, params}` | emitted before executing any database query.
| `error` | the error caught | emitted when an error occurs while executing a query
| `finish` | | emitted right after the query execution is terminated (one way or another)

# Static functions
## `DbClientPg.normalizeSQL (sql)`
Returns the `sql` string with all `?`s replaced with `$1`, `$2` and so on.

`?` occurring right after `::jsonb ` are not replaced (to let use [JSONB operators](https://www.postgresql.org/docs/current/functions-json.html)).

But `normalizeSQL ()` doesn't analyze SQL for comments nor string literals, so question marks inside such fragments will be replaced.

# Methods
## `do (sql, params = [])`
This asynchronous method executes the given `sql` with the given `params` list. Basically it forwards the call to the native [`client.query`](https://node-postgres.com/apis/client#clientquery) returning the same result or throwing the same error.

## `getArray (sql, params = [], options = {})`
This asynchronous method executes the given `sql` with the given `params` list and returns the resulting record set as an [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).
### Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `into` | `Array` | If set, retrieved records are pushed into this array, and it is returned upon a successful execution.

## `getStream (sql, params = [], options = {})`
This asynchronous method executes the given `sql` with the given `params` list and returns the resulting record set as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream.

### Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `rowMode` | `String` | If `'array'`, records are Arrays of column values, otherwise plain Objets (key-value pairs)