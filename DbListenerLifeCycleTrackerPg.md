`DbListenerLifeCycleTrackerPg` is a [LifeCycleTracker](https://github.com/do-/node-doix/wiki/LifeCycleTracker) descendant for tracking and logging [DbListenerPg](DbListenerPg)'s lifecycle.

# Constructor
Normally, this object is created automatically with [DbListenerPg](DbListenerPg), when its `logger` option is set.

# Methods
## `startMessage ()`
Returns `prefix` + 'started listening for DB notifications at ...'