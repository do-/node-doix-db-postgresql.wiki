`DbCallTrackerPg` is a [DbCallTracker](https://github.com/do-/node-doix-db/wiki/DbCallTracker) descendant with some PostgreSQL specifics.

It's the default for [DbPoolPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbPoolPg)'s `trackerClass`. Application developers may replace it by another similar class but should never need to instantiate it directly.

# Methods
## `noticeMessage (noticeMessage)`
Transforms a node-postgres' [NoticeMessage](https://node-postgres.com/apis/client#notice) into a `{level: 'notice', message: ...}` [winston](https://github.com/winstonjs/winston) compatible object.