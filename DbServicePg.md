`DbServicePg` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) that creates and launches jobs based on [notification](https://node-postgres.com/apis/client#notification)s incoming from a [DbListenerPg](DbListenerPg).

A [Job](https://github.com/do-/node-doix/wiki/Job) is produced, the raw `Notification` is injected as its `notification` field and [toComplete ()](https://github.com/do-/node-doix/wiki/Job#tocomplete-) is launched.

```js
const mailChannel = new DbServicePg(app, {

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

## `test (notification)`
Tries to parse `notification.payload` as JSON and returns `true` if the result is an Object, `false` for any other non empty string `notification.payload`. Throws Error if the `notification` is not processable at all.

## `process (notification)`
If `getQueue (notification)` returns a non-`null` value (thus, a [Queue](https://github.com/do-/node-doix/wiki/Queue) instance), calls its [check ()](https://github.com/do-/node-doix/wiki/Queue#check-) method.

Creates a new [Job](https://github.com/do-/node-doix/wiki/Job) instance, injects `notification`, sets event handlers and launches the execution.