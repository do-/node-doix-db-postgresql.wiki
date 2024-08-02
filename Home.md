`doix-db-postgresql` is a plug in for the [doix](https://github.com/do-/node-doix) framework implementing an interface to the [PostgreSQL](https://www.postgresql.org/) DBMS.

# Reference
* [DbClientPg](DbClientPg) — main API
  * [DbCallTrackerPg](DbCallTrackerPg) — log records generator
* [DbPoolPg](DbPoolPg) — connections pool
* [DbLangPg](DbLangPg) — SQL generator 
* [DbListenerPg](DbListenerPg) — notifications listener
  * notification handlers:
    * [DbServicePg](DbServicePg) — translates [notification](https://github.com/do-/node-doix-db-postgresql/wiki/DbNotificationPg)s into [Job](https://github.com/do-/node-doix/wiki/Job)s
    * [DbQueuesRouterPg](DbQueuesRouterPg) — invokes [queue](https://github.com/do-/node-doix-db-postgresql/wiki/DbQueuePg) checking processes
  * helper classes:
    * [DbNotificationPg](DbNotificationPg) — single notification
    * [DbListenerLifeCycleTrackerPg](DbListenerLifeCycleTrackerPg) — listener's life cycle tacker
* [DbTableXformerPg](DbTableXformerPg) — a helper class for reading DB metainformation