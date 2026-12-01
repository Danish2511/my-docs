# Routes and Endpoints

## What is a route?

A route defines how a message moves from an input endpoint through processing steps and, optionally, to one or more output endpoints.

A route commonly starts with `from()` and then defines processing steps.

```java
from("direct:input")
    .log("Received: ${body}")
    .to("direct:output");
```

## What is an endpoint?

An endpoint represents a source or destination that Camel can communicate with. Endpoint URIs commonly follow this pattern:

```text
component:resource?options
```

Examples:

```text
file:input
timer:poller?period=5000
kafka:orders
direct:processOrder
```

The exact URI syntax and options depend on the component.

## What is a component?

A component provides the implementation that understands a technology or protocol. For example, the Kafka component provides Kafka connectivity and creates Kafka endpoints.

## Remember

A route defines the integration flow; endpoints identify where messages enter or leave that flow.

Official reference: [Routes](https://camel.apache.org/manual/routes.html).
