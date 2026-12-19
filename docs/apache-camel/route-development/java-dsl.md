# Java DSL

The Java DSL is a fluent API for describing routes inside a `RouteBuilder` class.

## Anatomy

```java
import org.apache.camel.builder.RouteBuilder;

public class OrderRoutes extends RouteBuilder {

    @Override
    public void configure() {
        from("timer:orders?period=10000")          // consumer
            .routeId("order-timer")                // give it an id
            .setBody(constant("{\"id\":\"A-1\"}")) // step
            .log("Sending ${body}")                // step
            .to("direct:send");                    // producer

        from("direct:send")
            .routeId("order-send")
            .log("Got ${body}");
    }
}
```

- One class can hold **many routes**.
- `configure()` runs once at startup; it *declares* routes, it does not execute them.
- Chain steps with `.`. Use `.end()` to close a block such as `choice`, `split` or `filter`.

## Where the file goes

| Runtime | Put the class... |
|---|---|
| Camel CLI | In the folder: `camel run OrderRoutes.java` |
| Spring Boot | In your source tree, annotated with `@Component` |
| Camel Main / Quarkus | In your source tree (auto-discovered) |

## Common steps

```java
from("direct:start")
    .setHeader("source", constant("api"))              // header with a fixed value
    .setHeader("id", simple("${body.id}"))             // header from the body
    .setBody(simple("Order ${header.id}"))             // replace the body
    .transform().simple("${body.toUpperCase()}")       // same idea
    .filter(simple("${header.id} != null"))            // keep only matching
        .log("has id")
    .end()
    .process(exchange -> { /* custom code */ })
    .bean(MyService.class, "doWork")                   // call a bean method
    .to("log:out");
```

## Routing with `choice`

```java
.choice()
    .when(simple("${body.total} > 1000")).to("direct:high")
    .when(simple("${body.total} > 100")).to("direct:medium")
    .otherwise().to("direct:low")
.end()
```

## Configuration values

Use `{{placeholders}}` so no environment-specific value is hard-coded:

```java
from("kafka:{{app.input-topic}}?groupId={{app.group}}")
    .to("file:{{app.archive-dir}}");
```

```properties
app.input-topic=orders
app.group=archiver
app.archive-dir=data/archive
```

## Error handling at route-builder level

```java
@Override
public void configure() {
    onException(java.io.IOException.class)
        .maximumRedeliveries(3)
        .redeliveryDelay(2000)
        .handled(true)
        .to("direct:failed");

    from("file:inbox").to("http://partner.example.com/upload");
}
```

Details in [Error Handling](../error-handling/index.md).

## REST endpoints

```java
restConfiguration().component("platform-http");

rest("/orders")
    .post()
    .consumes("application/json")
    .to("direct:new-order");

from("direct:new-order")
    .log("New order ${body}")
    .setBody(constant("{\"status\":\"accepted\"}"));
```

## Tips

- Keep each route small and **named** (`routeId`).
- Link routes with `direct:`; put business logic in beans, not long lambdas.
- Prefer `simple(...)` expressions over string concatenation.
- Use constants for header names that you reuse.

Next: [YAML DSL](yaml-dsl.md).
