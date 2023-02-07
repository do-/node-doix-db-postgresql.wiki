This [DbClientPg](DbClientPg)'s asynchronous method executes the given `sql` with the given `params` list (or the given [DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery)) and returns the first record fetched as a plain Object or an Array of values.

For a an empty selection, `options.notFound` (`{}` by default) is returned or thrown (if it is an Error instance).

```js
  const {db} = this

  const user = await db.getObject (
    'SELECT * FROM users WHERE id = ?'
    , [id] 
//  , {
//    notFound: {id: 0, label: 'Anonymous'} // Error (`User ${id} not found`),
//  }
  )

// or

  const user = await db.getObject (
    db.model.createQuery (['users', {filters: ['id', '=', id]}])
//  , null // ignored
//  , {
//    notFound: {id: 0, label: 'Anonymous'} // Error (`User ${id} not found`),
//  }
  )
```

All records but the first one are discarded. The cursor is closed immediately.
# Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `notFound` | any | This value is returned or thrown if no record were selected at all.
| `rowMode` | | Same as for [getArray](getArray), but only have sense for internal use
