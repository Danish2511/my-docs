# Components

A component adds a technology to Camel. These are the ones you will meet first.

| Component | URI example | Direction | Use |
|---|---|---|---|
| `timer` | `timer:tick?period=5000` | consume | Trigger a route on a schedule |
| `scheduler` | `scheduler:job?delay=60000` | consume | Poll on a schedule |
| `direct` | `direct:name` | both | Call another route (synchronous) |
| `seda` | `seda:name` | both | In-memory async queue |
| `log` | `log:audit` | produce | Write to the log |
| `mock` | `mock:result` | produce | Assert in tests |
| `file` | `file:inbox?noop=true` | both | Local or mounted folders |
| `sftp` / `ftp` | `sftp:host/dir?username=u` | both | Remote file transfer |
| `http` | `https://api.example.com/x` | produce | Call a REST API |
| `platform-http` | `platform-http:/orders` | consume | Expose an HTTP endpoint |
| `kafka` | `kafka:orders?groupId=g` | both | Apache Kafka |
| `jms` / `activemq` | `jms:queue:orders` | both | JMS brokers |
| `sql` | `sql:select ...` | both | Relational databases |

Full list: [camel.apache.org/components](https://camel.apache.org/components/)

## Detailed pages

- [Files and SFTP](file-and-sftp.md)
- [HTTP and REST](http-and-rest.md)
- [Apache Kafka](kafka.md)
- [SQL and databases](sql.md)

## How to use any component

1. Find it in the [component reference](https://camel.apache.org/components/) and read its **URI format** and **options**.
2. Add the dependency (the CLI does this for you; Maven needs `camel-<name>-starter` on Spring Boot).
3. Use the URI in `from(...)` or `to(...)`.
4. Set shared options once in `application.properties` as `camel.component.<name>.<option>`.

!!! tip "Options in the URI or in properties?"
    Per-route options (topic, folder, group id) go in the URI. Shared, environment-specific values (broker addresses, credentials) go in properties or environment variables.
