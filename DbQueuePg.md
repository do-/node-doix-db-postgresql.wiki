`DbQueuePg` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) descendant bound to [DbViewQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbViewQueuePg). Insances of this class produce [Job](https://github.com/do-/node-doix/wiki/Job)s from the underlying SQL view records.

# Properties

See [JobSource's Properties](https://github.com/do-/node-doix/wiki/JobSource#Properties)

| Name | Type | Description | Notes
| ------| -- |-- |-- |
| `order` | `String` | The `ORDER BY` clause for selecting records to process first| For FIFO semantics, oldest first