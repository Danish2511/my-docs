# Java DSL

The Java DSL lets you define Camel routes using Java code. A common approach is to extend `RouteBuilder` and implement `configure()`.

```java
import org.apache.camel.builder.RouteBuilder;

public class OrderRoute extends RouteBuilder {
    @Override
    public void configure() {
        from("direct:orders")
            .routeId("orders-route")
            .log("Received order: ${body}")
            .to("direct:validate-order");
    }
}
```

## Important methods

- `from()` — defines the input endpoint.
- `routeId()` — assigns a readable route identifier.
- `log()` — logs information.
- `to()` — sends the Exchange to another endpoint.
- `process()` — invokes custom processing logic.

## When to use Java DSL

Use Java DSL when you want compile-time language support, Java-based refactoring, and integration logic closely tied to Java classes.

Official reference: [Java DSL](https://camel.apache.org/manual/java-dsl.html).
