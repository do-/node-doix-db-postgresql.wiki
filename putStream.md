This [DbClientPg](DbClientPg)'s asynchronous method returns a binary [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams) corresponding to a [COPY FROM STDIN](https://www.postgresql.org/docs/current/sql-copy.html) statement.

The result is an instance of a class provided by [pg-copy-streams](https://github.com/brianc/node-pg-copy-streams).

```js
  const {db} = this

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

  fs.createReadStream ('/tmp/payments.txt').pipe (os)
```