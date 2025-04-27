`doix-db-postgresql` is a [doix-db](https://github.com/do-/node-doix-db/wiki) plugin for the [PostgreSQL](https://www.postgresql.org/) DBMS.

# tl;dr

Add a [DbPoolPg instance](https://github.com/do-/node-doix-db-postgresql/wiki/DbPoolPg#constructor) to your [Application](https://github.com/do-/node-doix/wiki/Application)'s `pools`. 

That's it. Now, for a pool named `'db'` (like one in our example), `this.db` will appear to be a corresponding [DbClient](https://github.com/do-/node-doix-db/wiki/DbClient):

```js
const one = await this.db.getscalar (`SELECT 1`)
```

# Reference
* General purpose:
  * [DbClientPg](DbClientPg) — main API
  * [DbPoolPg](DbPoolPg) — connections pool
  * [DbLangPg](DbLangPg) — SQL generator 
* Notifications relatad:
  * [DbListenerPg](DbListenerPg) — notifications listener
    * [DbServicePg](DbServicePg) — translates [notification](https://github.com/do-/node-doix-db-postgresql/wiki/DbNotificationPg)s into [Job](https://github.com/do-/node-doix/wiki/Job)s
    * [DbQueuesRouterPg](DbQueuesRouterPg) — invokes [queue](https://github.com/do-/node-doix-db-postgresql/wiki/DbQueuePg) checking processes
    * [DbNotificationPg](DbNotificationPg) — single notification
* Helper:
    * [DbTableXformerPg](DbTableXformerPg) — a helper class for reading DB metainformation