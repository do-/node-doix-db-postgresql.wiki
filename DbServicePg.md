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
The signature here is just like the [parent class](https://github.com/do-/node-doix/wiki/JobSource). Only the `test` option is added.

# Properties
| Name | Type | Default | Description
| ---- | -- | -- | -- |
| `test` | [DbNotificationPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbNotificationPg) => Boolean | n => n.isJSON | Message selector, see [Router](https://github.com/do-/node-doix/wiki/Router) for details

## `process (notification)`
Creates a new [Job](https://github.com/do-/node-doix/wiki/Job) instance with `.rq` parsed from `notification.payload` during the prior `test (notification)`.