This [DbClientPg](DbClientPg)'s asynchronous method updates fields of a single previously existing record of a given table to new values.

```js
await db.update ('users', {id: 1, id_role: 1, label: 'Administrator'})
```

The 1st argument is the name of a [DbRelation](https://github.com/do-/node-doix-db/wiki/DbRelation) (most probably [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable)) in a [db.model](https://github.com/do-/node-doix-db/wiki/DbModel).

The 2nd agrument is the data object (the record to be stored) that must contain:
* all primary key (`pk`) components;
* all properties with known new values.

Non-changing fields (e. g. all fetched with previous [getObject](getObject)) may be present in `data` or omitted from it.

`undefined` and unknown properties are silently ignored.

`null`s for non-`nullable` `columns` mean reset to `DEFAULT` values.