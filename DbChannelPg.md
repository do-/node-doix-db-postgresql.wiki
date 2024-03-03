`DbChannelPg` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) that creates and launches jobs for each [notification](https://node-postgres.com/apis/client#notification) received from a [DbListenerPg](DbListenerPg).

Each job produced have the raw `Notification` injected as the `notification` field.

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
The signature here is just like the [parent class](https://github.com/do-/node-doix/wiki/JobSource). Only some specific option added, see below.

## Options
| Name | Description
| ---- | -- |
| `on` | a bag of event handlers (inherited)
| `name` | what to [LISTEN](https://www.postgresql.org/docs/current/sql-listen.html) on

# Methods
## `process (notification)`
Creates a new [Job](https://github.com/do-/node-doix/wiki/Job) instance, injects `notification`, sets event handlers and launches the execution.