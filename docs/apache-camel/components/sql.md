# SQL and Databases

The `sql` component runs SQL statements through a JDBC `DataSource`.

## Setup

You need:

1. The component: `camel-sql` (`camel-sql-starter` on Spring Boot).
2. A JDBC driver for your database.
3. A `DataSource`. In Spring Boot, configure `spring.datasource.*` and Camel finds it.

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/shop
spring.datasource.username=shop
spring.datasource.password=${DB_PASSWORD}
```

## Insert a row (producer)

Named parameters use `:#name`, read from the **body** (a Map) or from headers:

```java
from("direct:save-order")
    .unmarshal().json()                                   // body becomes a Map
    .to("sql:insert into orders(id, customer, total) values (:#id, :#customer, :#total)"
        + "?dataSource=#dataSource");
```

## Query rows (producer)

```java
from("direct:find-orders")
    .setHeader("customer", constant("ACME"))
    .to("sql:select * from orders where customer = :#customer?dataSource=#dataSource")
    .log("Found ${header.CamelSqlRowCount} rows: ${body}");
```

The result body is a `List<Map<String,Object>>`; `CamelSqlRowCount` is the count.

## Poll a table (consumer)

Read new rows, then mark them so they are not read again:

```java
from("sql:select * from orders where status = 'NEW'"
        + "?dataSource=#dataSource"
        + "&onConsume=update orders set status = 'DONE' where id = :#id"
        + "&onConsumeFailed=update orders set status = 'FAILED' where id = :#id"
        + "&delay=5000")
    .routeId("order-poller")
    .log("New order ${body}")
    .to("direct:process-order");
```

By default each row is sent as a **separate message**. Use `useIterator=false` to receive the whole list at once.

| Option | Meaning |
|---|---|
| `dataSource` | `#beanName` of the DataSource |
| `onConsume` | Statement run after a row is processed successfully |
| `onConsumeFailed` | Statement run if processing fails |
| `onConsumeBatchComplete` | Statement run after the whole batch |
| `delay` | Poll interval in ms |
| `maxMessagesPerPoll` | Limit rows per poll |
| `useIterator` | One message per row (default) or one list |

!!! warning "Beware of SQL injection"
    Always use `:#name` parameters. Never build a SQL string by concatenating values from a message.

!!! tip "Transactions and big jobs"
    For multi-step transactional work, use Spring transactions (`.transacted()`). For large data moves, prefer batch inserts or a database tool and let Camel orchestrate rather than copy row by row.

Next: [Error Handling](../error-handling/index.md).
