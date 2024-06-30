`DbViewQueuePg` is a [DbView](https://github.com/do-/node-doix-db/wiki/DbView) descendant with the extra property named `queue`.

At the database level, the [SQL view](https://en.wikipedia.org/wiki/View_(SQL)) is just the same as described by the parent class. The `queue` property just helps treating the view as a [FIFO queue](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)).

Records are presumed to be read sequentially, according to `queue.order`. Each record read should launch a [Job](https://github.com/do-/node-doix/wiki/Job) instance with `job.rq` set to the record content with the addition of `queue.rq`.

# Properties

See [DbObject's Properties](https://github.com/do-/node-doix-db/wiki/DbObject#Properties)

See [DbRelation's Properties](https://github.com/do-/node-doix-db/wiki/DbRelation#Properties)

See [DbView's Properties](https://github.com/do-/node-doix-db/wiki/DbView#Properties)

| Name | Type | Description 
| ------| -- |-- |
| `queue` | `Object` | See below

## `queue`

| Name | Type | Description | Notes
| ------| -- |-- |-- |
| `order` | `String` | The `ORDER BY` clause for selecting records to process first| For FIFO semantics, oldest first
| `rq` | `Object` | components to add to the [Job](https://github.com/do-/node-doix/wiki/Job)'s `rq` property | Normally, `type` and `action`

# Methods
## `setRq (job, record)`
For a given [`job`](https://github.com/do-/node-doix/wiki/Job) and a `record` (normally, fetched with [peek](https://github.com/do-/node-doix-db-postgresql/wiki/DbClientPg#peek-queue)), sets `job.rq` to the `record` contents with the addition of `queue.rq`. For a `null` record, sets `job.rq` to the empty object `{}` (thus, preventing any further operations not raising any error).

# Sample description
```js
// module.exports = 
{

    label: 'Some queue',

    columns: {
        uuid    : 'uuid      // primary key',
        ts      : 'timestamp // when created',
        data    : 'jsonb     // what to send out',
    },
    
    pk: 'uuid',

    queue: {
        rq:         {type: 'some_notifications', action: 'process'},
        order:      'ts DESC',
//      maxPending: 1,                      // default: order guaranteed
//      lag:        [0, 10, 1000, Infinity] // example: slow down on errors, stop on 3rd in a row
//      maxLatency: 10000,                  // execution time limit
//      on:         {start: function () {...this...}, ...}, 
//      globals:    ...,
//      generators: ...,
    },

    sql: `
        SELECT
            uuid
            , ts
            , data
        FROM
            base_table
        WHERE
            is_to_process  /* should have an index with that condition */
    `,

}
```