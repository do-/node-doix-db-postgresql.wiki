`DbClientPg` is a [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient) descendant for [PostgreSQL](https://www.postgresql.org/): a wrapper above [pg](https://node-postgres.com/apis/client) for using in `doix` [Job](https://github.com/do-/node-doix/wiki/Job)s.

# Methods
See [parent class](https://github.com/do-/node-doix-db/wiki/DbClient#methods)

## `insert (tableName, record, options)`
This [inherited](https://github.com/do-/node-doix-db/wiki/DbClient#insert-tablename-record-options) method supports an extra option:
|Name|Description|
|-|-|
|`onlyIfMissing`|If `true`, the `INSERT` statement is appended with the `ON CONFLICT DO NOTHING` clause, so in case of any unique key violation no data is changed at all. (Note: the `ON CONFLICT DO UPDATE` feature is available through the use of the [upsert](upsert) method)|

## `putStream (tableName, columns, options)`
This  asynchronous method returns a binary [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams) corresponding to a [COPY FROM STDIN](https://www.postgresql.org/docs/current/sql-copy.html) statement.

The result is an instance of a class provided by [pg-copy-streams](https://github.com/brianc/node-pg-copy-streams).

```js
const {db} = this

await new Promise ((ok, fail) => {

  const os = await db.putStream (
    'payments'
    , ['article', 'amount'] // mandatory
    , {                     // optional; names are case insensitive
//    FORMAT: 'text',
//    FREEZE: false,
//    DELIMITER: '\t',
//    NULL '',
//    HEADER: false,
//    QUOTE: '"',
//    ESCAPE: '\',
//    FORCE_QUOTE: ['article'], // '*'
//    FORCE_NOT_NULL: ['article'],
//    FORCE_NULL: ['article'],
//    ENCODING: 'utf-8'    
    }
  )

  os.on ('error', fail)
  os.on ('finish', ok)

  fs.createReadStream ('/tmp/payments.txt').pipe (os)

}
```