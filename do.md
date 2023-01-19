This [DbClientPg](DbClientPg)'s asynchronous method executes the given `sql` with the given `params` list. 

Basically it forwards the call to the native [`client.query`](https://node-postgres.com/apis/client#clientquery) returning the same result or throwing the same error.

```
const t = 'my_table', id = 1
const {db} = this

await db.do (`DROP TABLE IF EXISTS ${t}`)
await db.do (`CREATE TABLE ${t} (id INT)`)
await db.do (`INSERT INTO ${t} (id) VALUES (?)`, [id])
```

The fist argument is not necessary a DDL / DML statement, though it's presumed that data selection is better done with [getArray](getArray), [getStream](getStream) and other getter methods.