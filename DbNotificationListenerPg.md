`DbNotificationListenerPg` is a `doix` [Router](https://github.com/do-/node-doix/wiki/Router) that [LISTEN](https://www.postgresql.org/docs/current/sql-listen.html)s to a PostrgreSQL notification channel and forwards the incoming strings to registered processors: normally, [RequestProcessor](https://github.com/do-/node-doix/wiki/RequestProcessor) instances.

# Constructor

```js
const {DbNotificationListenerPg} = require ('doix-db-postgresql')

const router = new DbNotificationListenerPg ({
    db: {host: '127.0.0.1', port: 5432},
    channel: 'myChannel',
})

// add message processors here

router.listen ()
```

The only parameter here is the bag of options.

## Options
| Name | Description
| ----------| - 
| `db` | options forwarded to the [native](https://node-postgres.com/apis/pool#new-pool) constructor
| `channel` | name of the channel to [LISTEN](https://www.postgresql.org/docs/current/sql-listen.html) to

## Events
| Name | Description
| ----------| - 
| `start` | emitted at the end of the `listen ()` method
| `finish` | emitted at the end of the `close ()` method

# Methods
## `listen ()`
Starts listening to incoming requests. For each of them, feeds the string received to the first matching processor, following the basic [Router](https://github.com/do-/node-doix/wiki/Router) logic.

## `close ()`
This asynchronous method makes the router stop listening to incoming requests.