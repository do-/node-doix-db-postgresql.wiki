This [DbClientPg](DbClientPg)'s asynchronous method creates a new record in a given table with given values.

```js
await db.insert (
    'users', 
    {id: 1, id_role: 1, label: 'Administrator'},
//  {onlyIfMissing: true},
)
```

The 1st argument is the name of a [DbRelation](https://github.com/do-/node-doix-db/wiki/DbRelation) (most probably [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable)) in a [db.model](https://github.com/do-/node-doix-db/wiki/DbModel).

The 2nd agrument is the data object: the record to be added. Normally, its properties must correspond by name to the `columns`. Unknown properties are silently ignored. And so are `undefined` properties -- unlike `null` valued fields that do appear in the generated SQL (and may cause errors when set to `NOT NULL` columns).

If the `data` object contain no defined known property al all, a record with all `DEFAULT VALUES` is inserted.

The 3nd agrument is the bag of options

|Name|Description|
|-|-|
|`onlyIfMissing`|If `true`, the `INSERT` statement is appended with the `ON CONFLICT DO NOTHING` clause, so in case of any unique key violation no data is changed at all. (Note: the `ON CONFLICT DO UPDATE` feature is available through the use of the [upsert](upsert) method)|
