# Error Handling

Integrations fail: networks drop, partners return errors, data is malformed. Camel gives you layered tools so a failure is retried, routed or reported instead of lost.

```mermaid
flowchart TB
    A[Step throws an exception] --> B{"onException<br/>matches?"}
    B -- yes --> C["Retry per redelivery policy"]
    C --> D{Still failing?}
    D -- no --> OK[Continue route]
    D -- yes --> E{handled?}
    E -- "handled(true)" --> F[Run onException steps, route ends cleanly]
    E -- no --> G["Error handler: dead letter or caller sees exception"]
    B -- no --> G
```

## The tools

| Tool | Scope | Use for |
|---|---|---|
| **`doTry` / `doCatch` / `doFinally`** | A few steps | Local handling, like Java try/catch |
| **`onException`** | One route builder, or all routes | Handle specific exception types |
| **Error handler** (default, dead letter) | Route builder or global | Retry and "last resort" for anything unhandled |

## `doTry` / `doCatch`

=== "Java"

    ```java
    from("direct:parse")
        .doTry()
            .unmarshal().json()
            .to("direct:save")
        .doCatch(com.fasterxml.jackson.core.JsonProcessingException.class)
            .log("Bad JSON: ${exception.message}")
            .setBody(constant("{\"error\":\"invalid json\"}"))
        .doFinally()
            .log("Done parsing")
        .end();
    ```

=== "YAML"

    ```yaml
    - doTry:
        steps:
          - unmarshal:
              json:
                library: Jackson
          - to: "direct:save"
        doCatch:
          - exception:
              - com.fasterxml.jackson.core.JsonProcessingException
            steps:
              - log: "Bad JSON: ${exception.message}"
        doFinally:
          steps:
            - log: "Done parsing"
    ```

Use it for a small block where you can *recover*. It maps directly to webMethods TRY/CATCH/FINALLY steps.

## `onException`

Handle an exception type for a whole route builder:

=== "Java"

    ```java
    onException(java.io.IOException.class)
        .maximumRedeliveries(3)
        .redeliveryDelay(2000)
        .useExponentialBackOff()
        .handled(true)
        .log("Gave up after retries: ${exception.message}")
        .to("direct:failed");
    ```

=== "YAML"

    ```yaml
    - onException:
        exception:
          - java.io.IOException
        redeliveryPolicy:
          maximumRedeliveries: 3
          redeliveryDelay: 2000
        handled:
          constant: true
        steps:
          - log: "Gave up after retries: ${exception.message}"
          - to: "direct:failed"
    ```

| Setting | Meaning |
|---|---|
| `maximumRedeliveries(n)` | Retry up to *n* times (`-1` forever, `0` never) |
| `redeliveryDelay(ms)` | Wait between retries |
| `useExponentialBackOff()` | Increase the delay each retry |
| `handled(true)` | Mark the problem **dealt with**: the caller sees success, not an exception |
| `continued(true)` | Ignore the error and **continue** the route after the failing step |
| `onWhen(predicate)` | Apply only when a condition is true |

**Handled vs continued:**

| | After `onException` steps run... |
|---|---|
| no flag | The exception still propagates to the caller |
| `handled(true)` | The route **stops here**; the exchange is treated as processed |
| `continued(true)` | The route **resumes** with the next step after the failure |

Order specific handlers before general ones:

```java
onException(IllegalArgumentException.class).handled(true).to("direct:bad-data");
onException(Exception.class).maximumRedeliveries(2).handled(true).to("direct:unexpected");
```

## Dead Letter Channel

A **dead letter channel** sends a message that keeps failing to a safe place (queue, topic, folder) so nothing is lost and the main flow keeps running.

```java
public class MyRoutes extends RouteBuilder {
    @Override
    public void configure() {
        errorHandler(deadLetterChannel("kafka:orders.dlq")
            .maximumRedeliveries(3)
            .redeliveryDelay(1000)
            .useOriginalMessage());           // send the original input, not a half-transformed body

        from("kafka:orders?groupId=billing")
            .to("direct:bill");
    }
}
```

- `useOriginalMessage()` puts the message *as it was when it entered the route* on the dead-letter destination, which makes it replayable.
- Add diagnostic headers so operators know why it failed:

```java
onException(Exception.class)
    .setHeader("failureReason", simple("${exception.message}"))
    .setHeader("failedRoute", simple("${routeId}"));
```

## Useful exchange data in handlers

| Expression | Value |
|---|---|
| `${exception.message}` | Error message |
| `${exception.stacktrace}` | Full stack trace |
| `${exchangeProperty.CamelFailureRouteId}` | Route where it failed |
| `${exchangeProperty.CamelFailureEndpoint}` | Endpoint that failed |
| `${header.CamelRedeliveryCounter}` | Retry number |

## A sensible default pattern

1. A global **dead letter channel** with a few retries for transient failures.
2. `onException` for **known** business errors (bad data: no retry, log and park).
3. `doTry` only where you can genuinely recover.
4. Alerts on the dead-letter destination, so someone looks at it.

```java
errorHandler(deadLetterChannel("direct:dead").maximumRedeliveries(3).redeliveryDelay(1000));

onException(IllegalArgumentException.class)
    .maximumRedeliveries(0)               // bad data will not fix itself
    .handled(true)
    .to("direct:dead");

from("direct:dead")
    .log("PARKED ${exchangeId}: ${exception.message}")
    .to("kafka:orders.dlq");
```

!!! warning "Do not retry what cannot succeed"
    Retrying a malformed message wastes time. Retry **transient** faults (timeouts, 503s); send **permanent** ones (validation errors) straight to the dead letter.

Reference: [Exception clause](https://camel.apache.org/manual/exception-clause.html).

Next: [Testing](../testing/index.md).
