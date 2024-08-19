`DbQueuesRouterPg` is a companion object to [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) routing incoming [notification](https://node-postgres.com/apis/client#notification)s to [DbQueue](https://github.com/do-/node-doix-db/wiki/DbQueue) instances.

# Constructor

```js
const ch = new DbQueuesRouterPg (app, {
   name: 'QR',
// test: (dbNotificationPg) => true,
// on: {
//  'job-end': job => doSomething (job.result)
//  'job-error': [
//    job => reportOnce (job.error),
//    job => reportTwice (job.error),
//  ],
//},
})
```
## Parameters
| Name      | Description
| --------- | -- |
| `app`     | an [Application](Application) instance.
| `options` | a bag of options (see below)

### Options
| Name | Type | Default | Description
| ---- | -- | -- | -- |
| `name` | String | | the name, for logging
| `test`|[DbNotificationPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbNotificationPg) => Boolean|()=>true|the `test` selector see [Router](https://github.com/do-/node-protocol-agnostic-router/wiki/Router) for details
| `on` | Object | `{}` | a bag of [JobSource events](https://github.com/do-/node-doix/wiki/JobSource#events) handlers

# Properties
`listener` and `models` properties below are set while plugging this instance into some [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) by calling its [.add ()](https://github.com/do-/node-doix/wiki/Router#add-process-test) method.

| Name | Description
| ---- | -- |
| `app` | The [Application](https://github.com/do-/node-doix/wiki/Application) this instance is bound to
| `listener` | The [DbListenerPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbListenerPg) this instance is attached to
| `models` | [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) of [DbModel](https://github.com/do-/node-doix-db/wiki/DbModel)s of all [DbPoolPg](https://github.com/do-/node-doix-db-postgresql/wiki/DbPoolPg) from the `app.pools` connected to the same database as the `listener`

# Methods
## `getQueue (notification)`
Returns a [DbQueue](https://github.com/do-/node-doix-db/wiki/DbQueue) instance based on the `notification` value or throws an Error if none is found.

In the base implementation, scans `this.models` trying to [find](https://github.com/do-/node-doix-db/wiki/DbModel#find)s the queue by `getQueueName (notification)` as name.

## `getQueueName (notification)`
Returns a supposed [DbViewQueuePg](https://github.com/do-/node-doix-db-postgresql/wiki/DbViewQueuePg) name based on the `notification` value.

In the base implementation, returns `notification.payload` if it's a non empty string, otherwise, throws an Error.

## `registerQueue (queue)`
This method is called for each [DbQueue](https://github.com/do-/node-doix-db/wiki/DbQueue) found in the model when the `listener` property is set (normally, by calling [.add ()](https://github.com/do-/node-doix/wiki/Router#add-process-test)).

In the base implementation, it copies handlers from `this.on` to the target queue and then calls its `.check ()`.

## `[Router.PROCESS_MESSAGE] (notification)`
Invokes `getQueue (notification)`, then calls its result's [check ()](https://github.com/do-/node-doix/wiki/Queue#check-) method.
