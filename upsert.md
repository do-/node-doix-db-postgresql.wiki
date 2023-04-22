This [DbClientPg](DbClientPg)'s asynchronous method asserts that there exists a record in a given table with given values.

The record may be created or updated to the new state. Technically, an `INSERT ... ON CONFLICT ... DO UPDATE` statement is executed. (Note: the `ON CONFLICT DO NOTHING` feature is available through the use of the [insert](insert) method with the `onlyIfMissing` option).

```js
await db.upsert (
  'user_options', 
   {
     id_user: 1, 
     id_option: 10, 
     value: true.
   }, 
   {key: [
     'id_user', 
     'id_option',
   ]}
)
```

The 1st argument is the name of a [DbRelation](https://github.com/do-/node-doix-db/wiki/DbRelation) (most probably [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable)) in a [db.model](https://github.com/do-/node-doix-db/wiki/DbModel).

The 2nd agrument is the data object: the record to be stored. Normally, its properties must correspond by name to the `columns`. Unknown properties are silently ignored. And so are `undefined` properties -- unlike `null` valued fields that do appear in the generated SQL (and may cause errors when set to `NOT NULL` columns).

The 3rd agrument is the object containing the `key` option: the array of column names to be mentioned in the `ON CONFLICT` clause.