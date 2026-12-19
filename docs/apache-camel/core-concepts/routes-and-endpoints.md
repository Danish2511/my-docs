# Routes and Endpoints

## Route

A route is a processing path: **one input (`from`), then steps, then outputs (`to`)**.

=== "YAML"

    ```yaml
    - route:
        id: file-to-log
        from:
          uri: file:inbox
          steps:
            - log: "Processing ${header.CamelFileName}"
            - to:
                uri: log:done
    ```

=== "Java"

    ```java
    from("file:inbox")
        .routeId("file-to-log")
        .log("Processing ${header.CamelFileName}")
        .to("log:done");
    ```

Give every route an **id**. It makes logs, metrics and `camel get route` readable.

A route has exactly **one** `from`. A message can go to many `to` endpoints, and a route can be called by other routes.

## Endpoint and URI

An endpoint is an address written as a URI:

```text
scheme:path?option1=value1&option2=value2
```

| Part | Example | Meaning |
|---|---|---|
| **scheme** | `kafka` | Which component handles it |
| **path** | `orders` | Resource: a topic, folder, URL |
| **options** | `?groupId=app1` | Component settings |

Examples:

| URI | Meaning |
|---|---|
| `timer:tick?period=5000` | Fire every 5 seconds |
| `file:inbox?noop=true` | Read files from `inbox`, leave them in place |
| `kafka:orders?groupId=billing` | Kafka topic `orders`, consumer group `billing` |
| `http://api.example.com/items` | Call an HTTP service |
| `log:audit` | Write to the log |
| `direct:process` | Call another route in the same app |

## Consumer and producer

- `from(...)` is a **consumer**: it *waits for or polls* input and starts the route.
- `to(...)` is a **producer**: it *sends* the message to something.

```mermaid
flowchart LR
    A["from<br/>consumer"] --> B[steps] --> C["to<br/>producer"]
```

## Connecting routes: direct, seda, and others

Split big flows into small routes and link them.

| Component | Behaviour | Use for |
|---|---|---|
| `direct:name` | Synchronous call, same thread | Reusing logic, splitting a long route |
| `seda:name` | Asynchronous in-memory queue | Decoupling in one JVM |
| `kafka:`, `jms:` | External broker | Decoupling between applications |

```java
from("platform-http:/orders").to("direct:process-order");

from("direct:process-order")
    .log("Processing ${body}")
    .to("direct:save");
```

!!! tip "Good habit"
    Keep **transport** (`from` an HTTP call or topic) in a thin route that forwards to `direct:`, and put **logic** in the `direct:` route. The logic then tests without needing HTTP or Kafka.

## CamelContext

The `CamelContext` is the runtime that owns routes, components, the bean registry, type converters and error handling. Camel Main, Spring Boot and Quarkus create and start it for you. You rarely touch it directly; you declare routes and Camel does the rest.

Next: [Exchange and Message](exchange-and-message.md).
