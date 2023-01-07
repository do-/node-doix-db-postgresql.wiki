`DbPoolPg` is a [`doix` ResourcePool](https://github.com/do-/node-doix/wiki/ResourcePool) of connections to a PostgreSQL database.

It is a thin wrapper over the [native](https://node-postgres.com/apis/pool) driver's connection pool.

# Constructor
The class is designed to provide some [Application](https://github.com/do-/node-doix/wiki/Application)'s initialization parameters:

```js
const {Application} = require ('doix')
const {DbPoolPg} = require ('doix-db-postgresql')

const app = new Application ({
  pools: {
    db: new DbPoolPg ({
      db: {host: '127.0.0.1', port: 5432},
//    logger: ConsoleLogger.DEFAULT,
//    eventLoggerClass: require ('MySpecialDbLogger'),
    })
  }
})
```