# Components and Processors

## Components

A **component** is a plug-in that knows how to talk to one technology and creates **endpoints** for it. There are 300+; each is a separate library.

```text
kafka:orders  ->  "kafka" scheme  ->  camel-kafka component  ->  Kafka endpoint
```

Using one means two things:

1. **Dependency:** the component library must be on the classpath. The CLI adds it automatically; in Maven/Spring Boot you add it yourself (for example `camel-kafka-starter`).
2. **URI:** use its scheme in `from(...)` or `to(...)`.

Global settings go in `application.properties`:

```properties
camel.component.kafka.brokers=localhost:9092
camel.component.http.connection-timeout=5000
```

See [Components](../components/index.md) for the ones you will use most.

## Processors

A **processor** is any step that works on the exchange. Camel's built-in steps are processors; you can write your own.

| Step | What it does |
|---|---|
| `log` | Write to the log |
| `setBody`, `transform` | Replace the body |
| `setHeader`, `removeHeaders` | Change headers |
| `filter` | Continue only if a condition is true |
| `choice` | Route by condition |
| `split` | Process each part separately |
| `process` | Run your own Java code |
| `bean` | Call a method on a Java object |

### Custom code with `process`

Use a lambda for small logic:

```java
.process(exchange -> {
    String name = exchange.getMessage().getBody(String.class);
    exchange.getMessage().setBody(name.toUpperCase());
})
```

Or a class you can unit test:

```java
@Component("orderValidator")
public class OrderValidator implements Processor {
    @Override
    public void process(Exchange exchange) {
        Order order = exchange.getMessage().getBody(Order.class);
        if (order.getTotal() <= 0) {
            throw new IllegalArgumentException("Total must be positive");
        }
    }
}
```

```java
.process("orderValidator")     // by bean name
```

### Calling a bean

A bean is any Java object. Camel passes the body as the method argument and uses the return value as the new body:

```java
@Component("taxService")
public class TaxService {
    public double addTax(double amount) { return amount * 1.18; }
}
```

```java
.bean("taxService", "addTax")
```

=== "YAML"

    ```yaml
    - bean:
        ref: taxService
        method: addTax
    ```

=== "Java"

    ```java
    .bean("taxService", "addTax")
    ```

## Registry

Camel finds beans by name through its **registry**. In Spring Boot that is the Spring context, so any `@Component("name")` or `@Bean` is available. With the CLI, YAML can declare beans in a top-level `beans:` block (see [YAML DSL](../route-development/yaml-dsl.md)).

## Putting it together

```java
from("kafka:orders")
    .routeId("order-pipeline")
    .unmarshal().json(JsonLibrary.Jackson, Order.class)   // data format
    .process("orderValidator")                            // processor
    .bean("taxService", "addTax")                         // bean
    .to("log:processed");                                 // component
```

Next: [Simple Language](simple-language.md).
