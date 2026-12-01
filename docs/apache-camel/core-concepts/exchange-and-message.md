# Exchange and Message

## Message

A Message represents the data being processed. It includes a body and headers, and may also contain attachments depending on the message implementation.

Example:

```java
from("direct:input")
    .setHeader("sourceSystem", constant("TechVault"))
    .setBody(simple("Hello ${header.sourceSystem}"))
    .log("${body}");
```

## Exchange

An Exchange is the container Camel uses while processing a message through a route. It carries the message and related processing state, such as properties and exception information.

In common request/reply exchanges, Camel can represent the input and output messages.

## Why the distinction matters

- Use the Message to work with the payload and headers.
- Use the Exchange when you need broader context about the current processing.
- Use Exchange properties for values that need to travel across route steps but are not message headers.

The exact APIs available can depend on the Camel version and exchange pattern.

Official reference: [Exchange](https://camel.apache.org/manual/exchange.html).
