# Components and Processors

## Components

Components provide connectivity to external systems and technologies. Examples include file, HTTP, JMS, and Kafka components.

A component is commonly referenced through an endpoint URI:

```java
from("file:input")
    .to("log:received");
```

Here, `file` and `log` identify the components.

## Processors

A Processor is a unit of work that processes an Exchange. Processors can inspect or modify message data, call business logic, or perform other actions.

A custom processor can be written in Java:

```java
.process(exchange -> {
    String body = exchange.getMessage().getBody(String.class);
    exchange.getMessage().setBody(body.toUpperCase());
})
```

## DSL steps

Camel DSL also provides built-in steps such as `log`, `setBody`, `setHeader`, `filter`, and `choice`. These let you express common integration logic without writing a custom Processor for every operation.

Official references:

- [Camel architecture](https://camel.apache.org/manual/architecture.html)
- [DSL overview](https://camel.apache.org/manual/dsl.html)
