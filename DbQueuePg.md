`DbQueuePg` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) descendant bound to [DbViewQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbViewQueuePg).

Instances of this class produce [Job](https://github.com/do-/node-doix/wiki/Job)s using records from the underlying SQL view as request parameters.

# Constructor
Never to be called directly. Instances of this class are inner to [DbViewQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbViewQueuePg) ones.

# Properties

See [JobSource's Properties](https://github.com/do-/node-doix/wiki/JobSource#Properties)

| Name | Type | Description | Notes
| ------| -- |-- |-- |
| `order` | `String` | The `ORDER BY` clause for selecting records to process first| For FIFO semantics, oldest first

# Methods
## `process ()`
If `maxPending` is exhausted by `pending.size` (the queue is busy), does nothing.

Otherwise, creates a new [Job](https://github.com/do-/node-doix/wiki/Job), sets `onJobStart` and `onJobFinished` to its `start` and `finished` events and launches its execution.