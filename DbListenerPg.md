`DbListenerPg` is a [Router](https://github.com/do-/node-protocol-agnostic-router/wiki/Router) that [LISTEN](https://www.postgresql.org/docs/current/sql-listen.html)s to a PostrgreSQL notification channel and forwards the incoming strings to registered processors: normally, 
* [DbServicePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbServicePg) 
* [DbQueuesRouterPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbQueuesRouterPg)

instances.

# Constructor

```js
const {DbListenerPg, DbQueuesRouterPg} = require ('doix-db-postgresql')

const dbl = new DbListenerPg ({
    channel: 'hotline',
    db: {host: '127.0.0.1', port: 5432},
    logger
})

dbl.add (new DbServicePg (app1, {
  on: {
    start: function () {
//    this.rq = {type: 'mail', action: 'send', id: this.notification.payload)
//    this.rq = JSON.parse (this.notification.payload) // Generic example, be careful
    },
  },
}))

// dbl.add (new DbQueuesRouterPg (app2, {...}) 

await dbl.listen ()
```

The only parameter here is the bag of options.

## Options
| Name | Description
| ----------| - 
| `channel` | The channel name to [LISTEN](https://www.postgresql.org/docs/current/sql-listen.html) on
| `db` | options forwarded to the [native](https://node-postgres.com/apis/pool#new-pool) constructor

## Properties
| Name | Description
| ----------| - 
| `pool` | The [DbPoolPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbPoolPg) instance created according to `db` settings

## Events
| Name | Description
| ----------| - 
| `start` | emitted at the end of the `listen ()` method
| `notification` | emitted for each notification, with a [DbNotificationPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbNotificationPg) instance as payload
| `finish` | emitted at the end of the `close ()` method

# Methods
## `listen ()`
Starts [listening](https://www.postgresql.org/docs/current/sql-listen.html) to incoming [notifications](https://node-postgres.com/apis/client#notification). For each of them, creates a [DbNotificationPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbNotificationPg) instance and feeds it to the first matching processor, following the basic [Router](https://github.com/do-/node-doix/wiki/Router) logic.

## `close ()`
This asynchronous method makes the router stop listening to incoming requests.