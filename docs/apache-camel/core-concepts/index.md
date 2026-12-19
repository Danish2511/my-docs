# Core Concepts

Camel has a small vocabulary. Learn these seven ideas and every component works the same way.

```mermaid
flowchart LR
    subgraph CC[CamelContext]
        direction LR
        E1["Endpoint<br/>(from)"] --> RT[Route]
        RT --> P["Processors<br/>and EIPs"]
        P --> E2["Endpoint<br/>(to)"]
    end
    CO[Component] -. creates .-> E1
    CO -. creates .-> E2
    X[Exchange<br/>Message] -. flows through .-> RT
```

| Concept | Meaning | Page |
|---|---|---|
| **CamelContext** | Runtime holding routes, components, registry, settings | [Routes and Endpoints](routes-and-endpoints.md) |
| **Route** | Flow from one `from` through steps to `to` | [Routes and Endpoints](routes-and-endpoints.md) |
| **Endpoint** | Address of a system, written as a URI | [Routes and Endpoints](routes-and-endpoints.md) |
| **Component** | Factory for endpoints of one technology | [Components and Processors](components-and-processors.md) |
| **Exchange / Message** | The data in flight: body, headers, properties | [Exchange and Message](exchange-and-message.md) |
| **Processor** | A step that inspects or changes the exchange | [Components and Processors](components-and-processors.md) |
| **Expression language** | How you read values: `${body}`, `${header.x}` | [Simple Language](simple-language.md) |

Then two practical topics:

- [Data Formats and Type Converters](data-formats-and-converters.md): JSON, CSV, XML and automatic conversion.
- [Enterprise Integration Patterns](enterprise-integration-patterns.md): router, filter, splitter, aggregator, wire tap and more.

!!! tip "Reading order"
    Routes and Endpoints, then Exchange and Message, then Simple Language. Read the rest when you need them.
