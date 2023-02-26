This [DbClientPg](DbClientPg)'s asynchronous method updates fields of a single previously existing record of a given table to new values.

```js
await db.update ('users', {id: 1, id_role: 1, label: 'Administrator'})
```

