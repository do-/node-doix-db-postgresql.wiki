`DbEventLoggerPg` is an [EventLogger](https://github.com/do-/node-doix/wiki/EventLogger) descendant for tracking and logging [DbClientPg](DbClientPg)'s lifecycle.

This is the default `eventLoggerClass` used by [DbPoolPg](DbPoolPg). Application developers may replace it by another similar class but should never nedd to instantiate it directly.

Basically, it's a SQL + parameters formatter for log files.

# Methods
## `startMessage ()`
Returns `{level: 'info', message: prefix + '${sql} [${params}]'}`. The `sql`'s whitespace is normalized.