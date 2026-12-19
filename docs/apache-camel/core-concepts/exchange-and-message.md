# Exchange and Message

Whenever a route receives something, Camel creates an **Exchange**, a container that travels along the route.

```mermaid
flowchart TB
    subgraph EX[Exchange]
        direction TB
        subgraph MSG[Message]
            B[Body]
            H[Headers]
        end
        P[Properties]
        X[Exception, if any]
        ID[Exchange ID and pattern]
    end
```

## Message

| Part | What it holds | Example |
|---|---|---|
| **Body** | The payload | JSON text, file contents, a Java object |
| **Headers** | Key/value metadata about the message | `CamelFileName`, `Content-Type`, `kafka.KEY` |

## Exchange

| Part | What it holds |
|---|---|
| **Message** | The current message (body + headers) |
| **Properties** | Key/value data that lives **only inside the route** |
| **Exception** | The error, if a step failed |
| **Exchange ID** | Unique id used in logs |

## Headers vs properties

| | Header | Property |
|---|---|---|
| Travels with the message to endpoints | **Yes** (sent as HTTP/JMS/Kafka headers) | **No** |
| Survives a call to another system | Often replaced by the reply | Kept on the exchange |
| Use for | Information the next system should see | Internal route state |
| Simple syntax | `${header.name}` | `${exchangeProperty.name}` |

!!! warning "Headers can leak"
    Headers are passed to endpoints. A header such as `Authorization` set for one call can be sent to the *next* system too. Remove headers you do not want to pass on with `removeHeaders`.

## Reading and writing in routes

=== "YAML"

    ```yaml
    - setHeader:
        name: orderId
        simple: "${body}"
    - setProperty:
        name: startedAt
        simple: "${date:now:HH:mm:ss}"
    - setBody:
        simple: "Order ${header.orderId} at ${exchangeProperty.startedAt}"
    - removeHeaders:
        pattern: "Camel*"
    ```

=== "Java DSL"

    ```java
    .setHeader("orderId", simple("${body}"))
    .setProperty("startedAt", simple("${date:now:HH:mm:ss}"))
    .setBody(simple("Order ${header.orderId} at ${exchangeProperty.startedAt}"))
    .removeHeaders("Camel*")
    ```

=== "In a Java processor"

    ```java
    .process(exchange -> {
        String body = exchange.getMessage().getBody(String.class);
        exchange.getMessage().setHeader("length", body.length());
        exchange.setProperty("seen", true);
    })
    ```

## Body type conversion

Ask for the type you need and Camel converts it:

```java
String text = exchange.getMessage().getBody(String.class);
byte[] data = exchange.getMessage().getBody(byte[].class);
```

See [Data Formats and Type Converters](data-formats-and-converters.md).

## Exchange pattern

| Pattern | Meaning |
|---|---|
| **InOnly** | Fire and forget (a queue message, a file) |
| **InOut** | Request and reply (an HTTP call) |

Camel picks the right one for each component. You rarely set it yourself.

## Useful built-in headers

| Header | Set by | Meaning |
|---|---|---|
| `CamelFileName` | file | Name of the file |
| `CamelFileLength` | file | Size in bytes |
| `CamelHttpResponseCode` | http | Status code of a response |
| `CamelHttpMethod` | you | HTTP method for an outgoing call |
| `kafka.KEY`, `kafka.TOPIC`, `kafka.PARTITION`, `kafka.OFFSET` | kafka | Kafka metadata |

Next: [Components and Processors](components-and-processors.md).
