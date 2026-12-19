# What is Apache Camel?

Apache Camel is a lightweight Java **integration framework**. It lets you connect systems (files, queues, REST APIs, databases, Kafka, cloud services) by writing short *routes* instead of writing connection and transformation code by hand.

## The problem it solves

Every real system has to talk to other systems that use different protocols and data formats. Without a framework you write the same code again and again: open a connection, parse the data, retry on failure, log, close. Camel gives you:

- **300+ components** that already know how to talk to a technology (Kafka, JMS, HTTP, SFTP, SQL, AWS, Azure and more).
- **Enterprise Integration Patterns (EIPs):** well-known solutions such as *Content-Based Router*, *Splitter*, *Aggregator* and *Dead Letter Channel*, available as one-line steps.
- **A small, consistent model:** the same few concepts work for every technology.

## A route in one look

=== "YAML"

    ```yaml
    - route:
        from:
          uri: file:inbox
          steps:
            - log: "Got file ${header.CamelFileName}"
            - to:
                uri: kafka:orders
    ```

=== "Java"

    ```java
    from("file:inbox")
        .log("Got file ${header.CamelFileName}")
        .to("kafka:orders");
    ```

Read it aloud: *"When a file appears in `inbox`, log its name, then send it to the Kafka topic `orders`."*

## The building blocks

```mermaid
flowchart LR
    subgraph CamelContext
        direction LR
        A["Endpoint<br/>file:inbox"] --> B[Route]
        B --> C[Processors and EIPs]
        C --> D["Endpoint<br/>kafka:orders"]
    end
```

| Concept | One-line meaning |
|---|---|
| **CamelContext** | The runtime that holds all routes, components and settings |
| **Route** | A path from one input (`from`) through steps to outputs (`to`) |
| **Endpoint** | An address of a system, written as a URI such as `kafka:orders` |
| **Component** | The plug-in that creates endpoints for one technology |
| **Exchange / Message** | What flows through a route: a body, headers and properties |
| **Processor / EIP** | A step that changes, routes or checks the message |

Each is explained in [Core Concepts](../core-concepts/index.md).

## When to use Camel

- Moving or transforming data between systems (file to Kafka, REST to database, queue to queue).
- You need retries, dead-letter handling and routing rules without writing them yourself.
- You want a developer-friendly, code-first alternative to a heavy integration suite.
- You are building event-driven services around Kafka or messaging.

## When *not* to use it

- You only need one simple HTTP call in one service: a plain HTTP client is enough.
- You need a long-running, human-involved business workflow engine: use a workflow/BPM tool.
- Heavy data analytics or stream processing with windows and joins: use Kafka Streams or Flink and let Camel feed them.

## Ways to run Camel

| Style | Use it for |
|---|---|
| **Camel CLI (JBang)** | Learning, prototypes, quick tests. **Not for production.** |
| **Camel Main** | Small standalone Java apps |
| **Spring Boot** | Most enterprise services; Camel starters |
| **Quarkus** | Fast-starting, low-memory containers and native images |

You will start with the CLI, then export the same routes to Spring Boot. See [Projects](../projects/index.md).

!!! tip "Coming from webMethods?"
    A Camel **route** is like a webMethods **flow service**, and an **endpoint** is like an adapter or trigger. See the [mapping table](../reference/camel-for-webmethods-developers.md).

Next: [Prerequisites](prerequisites.md).
