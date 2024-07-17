`DbNotificationPg` is a class representing a PostgreSQL [notification](https://node-postgres.com/apis/client#notification) which payload may be a JSON serialization of an Object value.

# Properties
| Name | Description | Notes
| ---- | -- | -- |
| `processId` | PostgreSQL process ID | copied from the raw object
| `channel` | Channel name | copied from the raw object
| `payload` | The payload received | copied from the raw object
| `isJSON` | is `payload` parseable as [JSON Object](https://datatracker.ietf.org/doc/html/rfc8259#section-4) | calculated property
| `json` | if `isJSON`, the parsed `payload`, otherwise, `undefined` | calculated property


