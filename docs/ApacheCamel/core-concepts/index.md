# Apache Camel Core Concepts

Camel integrations become easier to understand when you know the main building blocks.

| Concept | Meaning |
|---|---|
| CamelContext | Runtime container that brings Camel's key services and routes together |
| Route | Processing flow from an input endpoint through zero or more steps |
| Endpoint | Address used to consume or send messages |
| Component | Integration extension that creates and manages endpoints |
| Exchange | Container representing a message exchange and its related state |
| Message | Data being processed, including body and headers |
| Processor | A processing step that can inspect or modify an Exchange |

## Recommended reading order

1. [Routes and endpoints](routes-and-endpoints.md)
2. [Exchange and message](exchange-and-message.md)
3. [Components and processors](components-and-processors.md)

Official reference: [Camel architecture](https://camel.apache.org/manual/architecture.html).
