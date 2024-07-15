`DbQueuesRouterPg` is a companion object to [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) routing incoming [notification](https://node-postgres.com/apis/client#notification)s to [DbQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbQueuePg) instances.

# Constructor

```js
const ch = new DbQueuesRouterPg (app)
```

# Properties
`listener` and `models` properties below are set while plugging this instance into some [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) by calling its [.add ()](https://github.com/do-/node-doix/wiki/Router#add-process-test) method.

| Name | Description
| ---- | -- |
| `app` | The [Application](https://github.com/do-/node-doix/wiki/Application) this instance is bound to
| `listener` | The [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) instance this channel is attached to
| `models` | [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) of [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel)s of all [DbPoolPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbPoolPg) from the `app.pools` connected to the same database as the `listener`

# Methods
## `getQueue (notification)`
Returns a [Queue](https://github.com/do-/node-doix/wiki/Queue) instance based on the `notification` value, or `undefined` if the `notification` doesn't correspond to any queue.

In the base implementation, scans `this.models` trying to [find](https://github.com/do-/node-doix-db/wiki/DbModel#find)s the queue by `notification.payload` as name.

## `process (notification)`
If `getQueue (notification)` returns a non-`null` value (thus, a [Queue](https://github.com/do-/node-doix/wiki/Queue) instance), calls its [check ()](https://github.com/do-/node-doix/wiki/Queue#check-) method.

Otherwise, creates a new [Job](https://github.com/do-/node-doix/wiki/Job) instance, injects `notification`, sets event handlers and launches the execution.