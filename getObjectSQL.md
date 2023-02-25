This internal method used by [getObject](getObject) generates a

```sql
SELECT * FROM ${qname} WHERE ${pk[0]}=? AND ${pk[1]}=? AND ... ${pk[n]}=?
```

request for a given [DbRelation](https://github.com/do-/node-doix-db/wiki/DbRelation) name.

If the input string is not a name known to the model, `null` is returned.

If the input string is a name of some object without a `pk`, an error is thrown.