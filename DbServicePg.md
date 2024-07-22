`DbServicePg` is a [JobSource](https://github.com/do-/node-doix/wiki/JobSource) that creates and launches jobs based on incoming [notification](https://node-postgres.com/apis/client#notification)s provided by a [DbListenerPg](DbListenerPg). For each [Job](https://github.com/do-/node-doix/wiki/Job) produced, and [toComplete ()](https://github.com/do-/node-doix/wiki/Job#tocomplete-) is immediately launched.

So it's like a [WebService](https://github.com/do-/node-doix-http/wiki/WebService), but bound to PostgreSQL protocol instead of HTTP.

# Constructor
The signature here is just like the [parent class](https://github.com/do-/node-doix/wiki/JobSource). Only the `test` option is added.

# Properties
| Name | Type | Default | Description
| ---- | -- | -- | -- |
| `test` | [DbNotificationPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbNotificationPg) => Boolean | n => n.isJSON | Message selector, see [Router](https://github.com/do-/node-doix/wiki/Router) for details

## `process (notification)`
Creates a new [Job](https://github.com/do-/node-doix/wiki/Job) instance with `.rq` parsed from `notification.payload` as JSON object.