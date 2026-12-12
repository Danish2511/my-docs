# What is Apache Camel?

Apache Camel is an open-source integration framework. It helps applications exchange data and coordinate work across different systems.

For example, an integration may:

1. Read an order from a REST API.
2. Validate and transform the order.
3. Publish the order to Kafka.
4. Log or route an error if processing fails.

Camel provides connectivity through **components** and lets you define message flows using **routes**.

## A simple mental model

- **Component:** Provides connectivity to a technology or protocol, such as HTTP, Kafka, or files.
- **Endpoint:** Identifies the specific source or destination used by a route.
- **Route:** Defines the steps a message follows.
- **Processor:** Performs an action on a message.
- **Exchange:** Represents the message exchange being processed.

## Example

```java
from("timer:orders?period=5000")
    .setBody(constant("New order received"))
    .log("${body}");
```

This route uses a timer endpoint as its input, sets a message body, and writes the body to the log.

## When is Camel useful?

- Connecting applications that use different protocols.
- Moving data between APIs, files, databases, and message brokers.
- Applying routing, filtering, transformation, and enrichment.
- Implementing Enterprise Integration Patterns (EIPs).

See also: [Apache Camel architecture](https://camel.apache.org/manual/architecture.html).
