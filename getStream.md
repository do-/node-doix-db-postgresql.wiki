This [DbClientPg](DbClientPg)'s asynchronous method executes the given `sql` with the given `params` list (or the given [DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery)) and returns the resulting record set as a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams) stream.

This is a wrapper around the [`pg-query-stream`](https://www.npmjs.com/package/pg-query-stream) module.

```js
  const {db} = this

  const is = await db.getStream (
    'SELECT * FROM in_data WHERE status = ?'
    , [100] 
//  , {rowMode: 'array'}
  )

/* or:
  const is = await db.getStream (
    db.model.createQuery (['in_data',
      {filters: ['status', '=', 100]}
    ])
//  , null // ignored
//  , {rowMode: 'array'}
  )
*/

  is.pipe (someWritable)
```

# Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `rowMode` | `undefined` or  `'array'` | If `'array'`, records are Arrays of column values, otherwise plain Objects (of key-value pairs). Unlike for [getArray](getArray), `'scalar'` option is not supported.