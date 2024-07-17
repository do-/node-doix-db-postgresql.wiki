`doix-db-postgresql` is a plug in for the [doix](https://github.com/do-/node-doix) framework implementing an interface to the [PostgreSQL](https://www.postgresql.org/) DBMS.

# Reference
* [DbClientPg](DbClientPg) — main API
  * [DbCallTrackerPg](DbCallTrackerPg) — log records generator
* [DbPoolPg](DbPoolPg) — connections pool
* [DbListenerPg](DbListenerPg) — notifications listener
  * [DbNotificationPg](DbNotificationPg) — single notification
  * [DbServicePg](DbServicePg) — notifications channel
  * [DbQueuesRouterPg](DbQueuesRouterPg)
  * [DbListenerLifeCycleTrackerPg](DbListenerLifeCycleTrackerPg) — listener's life cycle tacker
* [DbLangPg](DbLangPg) — SQL generator 
* [DbTableXformerPg](DbTableXformerPg) — a helper class for reading DB metainformation
* [DbViewQueuePg](DbViewQueuePg) — [DbView](https://github.com/do-/node-doix-db/wiki/DbView) + queueing parameters
  * [DbQueuePg](DbQueuePg) — the queue as a [JobSource](https://github.com/do-/node-doix/wiki/JobSource)