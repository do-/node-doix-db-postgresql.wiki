This [DbClientPg](DbClientPg)'s asynchronous method updates fields of a single previously existing record of a given table to new values.

```js
await db.update ('users', {id: 1, id_role: 1, label: 'Administrator'})
```

The 1st argument is the name of a [DbRelation](https://github.com/do-/node-doix-db/wiki/DbRelation) (most probably [DbTable](https://github.com/do-/node-doix-db/wiki/DbTable)) in a [db.model](https://github.com/do-/node-doix-db/wiki/DbModel).

The data object (2nd agrument) must contain:
