This [DbClientPg](DbClientPg)'s asynchronous method executes the given `sql` with the given `params` list (or the given [DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery)) and returns the limited portion of the resulting record set as an [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).
 
```js
  const COLUMNS = Symbol.for ('columns')
  const {db} = this

  const records = await db.getArray (
    'SELECT * FROM in_data WHERE status = ?'
    , [100] 
//  , {
//    rowMode: 'array', // 'scalar'
//    maxRows: 1000,
//    isPartial: true,
//  }
  )

/* or:
  const records = await db.getArray (
    db.model.createQuery (['in_data', 
      {filters: ['status', '=', 100]}
    ], {order: ['label'], limit: 10, offset: 0})
//  , null // ignored
//  , {
//    rowMode: 'array', // 'scalar'
//    maxRows: 1000,
//    isPartial: true,
//  }
  )
*/
  
  const columns = records [COLUMNS]

  for (const record of records)
     for (const {name, type} of columns)
        console.log (`${name} = ${record [name]} (${type})`)
```

# Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `maxRows` | `Number` | The maximum rows to be physically fetched, 1000 by default. 
| `rowMode` | `undefined`, `'array'` or `'scalar'` | See [below](#rowMode)
| `isPartial` | `Boolean` | If `true`, the (sql, params) result may be effectively larger than `maxRows`: only portion of it will be fetched. By default (and for any `isPartial` value but `true`), large result set will cause an Error. This option is reserved for internal use.

## `rowMode`
| Value | Description
| ---- | ---------- |
 `undefined`| Default mode: each record is represented by a plain [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
 `'array'`  | Records as [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)s of field values (as in [node-postgres](https://node-postgres.com/apis/client#clientquery))
 `'scalar'` | For each record, only the first (and, normally, the only) field value is fetched, e. g. `getArray ('SELECT id::int FROM users')` returns an array of numbers.

# Returned Array Extra Properties

The returned [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) value has some non-standard, [Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) named properties

| Name |Type| Description
| ---- | -- |-------- |
|`[Symbol.for ('columns')]`|[{name, type}]| result column definitions
|`[Symbol.for ('query')]`|[DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery)| copy of the 1st parameter, if it was a DbQuery
|`[Symbol.for ('count')]`|int| The result of [query.toCountingQuery](https://github.com/do-/node-doix-db/wiki/DbQuery#tocountingquery), if the 1st parameter was a DbQuery with `offset` option set.