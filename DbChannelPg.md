`DbChannelPg` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) that creates and launches jobs based on [notification](https://node-postgres.com/apis/client#notification)s incoming from a [DbListenerPg](DbListenerPg).

If `getQueue (notification)` finds a [DbQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbQueuePg), its [check ()](https://github.com/do-/node-doix/wiki/Queue#check-) method is called.

Otherwise, a [Job](https://github.com/do-/node-doix/wiki/Job) is produced, the raw `Notification` is injected as its `notification` field and [toComplete ()](https://github.com/do-/node-doix/wiki/Job#tocomplete-) is launched.

When a `DbChannelPg` gets [.add ()](https://github.com/do-/node-doix/wiki/Router#add-process-test)ed to a [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg), the [check ()](https://github.com/do-/node-doix/wiki/Queue#check-) is called for every [DbQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbQueuePg) found in hte database's model.

```js
const mailChannel = new DbChannelPg (app, {

        name: 'mail',

	on: {
		start: function () {
			this.rq = {type: 'mail', 'action': 'send', id: this.notification.payload}
		}
	},

})
```
# Constructor
The signature here is just like the [parent class](https://github.com/do-/node-doix/wiki/JobSource). Only the `name` option is added.

## Options
| Name | Description
| ---- | -- |
| `name` | what to [LISTEN](https://www.postgresql.org/docs/current/sql-listen.html) on

## Properties
Both properties below are set when the  channel is plugged into some [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) by calling its [.add ()](https://github.com/do-/node-doix/wiki/Router#add-process-test) method.

| Name | Description
| ---- | -- |
| `listener` | The [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) instance this channel is attached to
| `models` | [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) of [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel)s of all [DbPoolPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbPoolPg) from the `app.pools` connected to the same database as the `listener`

# Methods
## `getQueue (notification)`
Returns a [Queue](https://github.com/do-/node-doix/wiki/Queue) instance based on the `notification` value, or `undefined` if the `notification` doesn't correspond to any queue.

In the base implementation, scans `this.models` trying to [find](https://github.com/do-/node-doix-db/wiki/DbModel#find)s the queue by `notification.payload` as name.

## `process (notification)`
If `getQueue (notification)` returns a non-`null` value (thus, a [Queue](https://github.com/do-/node-doix/wiki/Queue) instance), calls its [check ()](https://github.com/do-/node-doix/wiki/Queue#check-) method.

Otherwise, creates a new [Job](https://github.com/do-/node-doix/wiki/Job) instance, injects `notification`, sets event handlers and launches the execution.