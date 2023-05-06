`DbClientPg` is a thin wrapper above the native PostgreSQL [client](https://node-postgres.com/apis/client) designed for using in `doix` [Job](https://github.com/do-/node-doix/wiki/Job)s.

Instances are created by [DbPoolPg](DbPoolPg) objects, part of [Application](https://github.com/do-/node-doix/wiki/Application). Application developers should never instantiate those objects directly. 

# Properties
| Name | Description
| ---- | ---------- |
| `uuid` | The unique ID of this client, mainly for logging purposes
| `raw` | The [pg.Client](https://node-postgres.com/apis/client) instance used by this wrapper
| `model` | a [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel) representing the database structure
| `lang` | An instance of [DbLangPg](DbLangPg) or its descendant used for generating/transforming query texts according to PostgreSQL dialect

# Events
| Name | Payload | Description
| ---- | ---|---------- |
| `start` | `{sql, params}` | emitted before executing any database query.
| `error` | the error caught | emitted when an error occurs while executing a query
| `finish` | | emitted right after the query execution is terminated (one way or another)

# Methods
| Name | Description
| ---- | ---------- |
| [do](do) | Execute an arbitrary statement
| [insert](insert) | Insert a single record
| [update](update) | Update a single record
| [upsert](upsert) | Upsert (INSERT ON CONFLICT UPDATE) a single record
| [getScalar](getScalar) | Select a single field value
| [getObject](getObject) | Select a single record as an [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
| [getArray](getArray) | Select a limited sequence of records as an [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
| [getStream](getStream) | Select an unlimited sequence of records as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream
| [getStreamOfExistingTables](getStreamOfExistingTables) | Lists tables as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream of [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable) objects 
| [putStream](putStream) | Provide a writable stream for a bulk load
