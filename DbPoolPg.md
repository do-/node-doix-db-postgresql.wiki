`DbPoolPg` is a [`doix` DbPool](https://github.com/do-/node-doix-db/wiki/DbPool) of connections to a PostgreSQL database.

It is a thin wrapper over the [native](https://node-postgres.com/apis/pool) driver's connection pool.

It provides access to databases for business methods executed by [Job](https://github.com/do-/node-doix/wiki/Job)s by injecting there proxy variables. For example, normally, the main application's database is represented by the pool named "db", so each `Job` have the `.db` property visible to business methods as `this.db`, instance of [DbClientPg](DbClientPg).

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
## Options
| Name | Description
| ------------- | ------------- |
| `db` | options forwarded to the [native](https://node-postgres.com/apis/pool#new-pool) constructor
| `logger` | A [winston](https://github.com/winstonjs/winston) like Logger object. Unless mentioned, all output goes to the containing [Job](https://github.com/do-/node-doix/wiki/Job)'s logger.
| `lang` | An instance of [DbLangPg](DbLangPg) or its descendant. A `new DbLangPg ()` is used by default
| `eventLoggerClass` | An [EventLogger](https://github.com/do-/node-doix/wiki/EventLogger) descendant class to create for each new client instance. By default, [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) is used.

# Properties
| Name | Description
| ---- | ---------- |
| `pool` | The [pg.Pool](https://node-postgres.com/apis/pool) instance used by this wrapper
| `logger` | Copy of the `logger` constructor option
| `lang` | Copy of the `lang` constructor option
| `eventLoggerClass` | Copy of the `eventLoggerClass` constructor option or [DbEventLogger](https://github.com/do-/node-doix-db/wiki/DbEventLogger) by default
| `wrapper` | always [DbClientPg](DbClientPg)
| `model` | a [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel) representing the database structure
| `globals` | an object of properties to be injected in each resource as is. For function valued properties, this works like using mixins.

# Methods
## `acquire ()`
This mandatory method is implemented by calling the native [connect ()](https://node-postgres.com/apis/pool#connect).model	a [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel) representing the database structure
globals	an object of properties to be injected in each resource as is. For function valued properties, this works like using mixins.

## `isToBegin (dbClientPg)`
Returns `booean` value indicating whether a `BEGIN` statement must be issued before any other by the given `dbClientPg`. Used internally by [onAcquire](https://github.com/do-/node-doix-db/wiki/DbPool#onacquire-db). In the default implementation, always returns `false`. Presumed to use the `dbClientPg.job.rq` value, e. g. check for magic parameter names like `'action'`.

## `isSameDbAs (dbPoolPg)`
Returns `booean` value indicating whether the argument is a DbPoolPg instance using the same `host`, `port`, `database` and `user` connection parameters as `this`.
