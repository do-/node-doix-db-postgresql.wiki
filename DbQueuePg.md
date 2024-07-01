`DbQueuePg` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) descendant bound to [DbViewQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbViewQueuePg). I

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
If `maxPending` is exhausted by `pending.size` (the queue is busy) or the underlying SQL view is empty, does nothing.

Fetches the first record in `order` from the SQL view and calls [createJob ()](https://github.com/do-/node-doix/wiki/JobSource#createjob-rq--) using the record as the `rq` argument.

Unless an error is thrown, schedules the next `process ()` call to the job's `finished` event and launches [job.toComplete ()](https://github.com/do-/node-doix/wiki/Job#tocomplete-)