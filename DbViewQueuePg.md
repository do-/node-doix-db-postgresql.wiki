`DbViewQueuePg` is a [DbView](https://github.com/do-/node-doix-db/wiki/DbView) descendant with the extra property named `queue`.

At the database level, the [SQL view](https://en.wikipedia.org/wiki/View_(SQL)) is just the same as described by the parent class.

The `queue` property just helps treating the view as a [FIFO queue](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)).