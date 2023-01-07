`DbClientPg` is a thin wrapper above the native PostgreSQL [client](https://node-postgres.com/apis/client) designed for using in `doix` [Job](https://github.com/do-/node-doix/wiki/Job)s.

Instances are created by [DbPoolPg](DbPoolPg) objects, part of [Application](https://github.com/do-/node-doix/wiki/Application). Application developers should never instantiate those objects directly. 