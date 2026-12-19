# Apache Camel: Start Here

Apache Camel is an open-source **integration framework**. You describe *where data comes from*, *what to do with it* and *where it goes*, and Camel supplies the connectors and the proven integration patterns.

This guide takes you from zero to a tested, containerised integration. Follow it in order the first time; use it as a reference afterwards.

!!! info "Versions used in this guide (December 2026)"
    - **Latest release:** Camel 4.24.0
    - **LTS releases:** 4.22.x (Java 17+, supported to Aug 2027) and 4.18.x (supported to Feb 2027)
    - **Camel CLI** needs **Java 21+**. Use an LTS release for production.

    Source: [camel.apache.org/download](https://camel.apache.org/download/)

## The learning path

| Step | What you do | Time |
|---|---|---|
| **1. [Getting Started](getting-started/index.md)** | Understand Camel, install Java and the Camel CLI, run your first route | 1 hour |
| **2. [Core Concepts](core-concepts/index.md)** | Learn routes, endpoints, exchanges, Simple language, data formats and the key integration patterns | 2 hours |
| **3. [Building Routes](route-development/index.md)** | Write routes in Java DSL and YAML DSL | 1 hour |
| **4. [Components](components/index.md)** | Use files, SFTP, HTTP/REST, Kafka and SQL | 2 hours |
| **5. [Errors and Testing](error-handling/index.md)** | Retry, dead-letter queues, `onException`, and tests with mocks | 1.5 hours |
| **6. [Real Project](projects/index.md)** | Build an order-integration service end to end on Spring Boot | 3 hours |
| **7. [Production](deployment/index.md)** | Docker, Kubernetes/AKS, health checks and metrics | 1.5 hours |
| **8. [Reference](reference/cheat-sheet.md)** | Cheat sheet, troubleshooting, Camel for webMethods developers, interview questions | as needed |

## How Camel fits together in one picture

```mermaid
flowchart LR
    S[Source system] -->|consume| F["from(...)<br/>consumer endpoint"]
    F --> R["Route steps<br/>filter, transform, split, choice"]
    R -->|produce| T["to(...)<br/>producer endpoint"]
    T --> D[Target system]
    R -. on failure .-> E[Error handler<br/>retry, dead letter]
```

## Before you start

- You can read basic Java or YAML. You do **not** need to know every integration pattern.
- A computer with Java 21, and about 1 GB of free disk for downloaded dependencies.
- Docker is useful from the Kafka and deployment chapters onward, but optional before that.

!!! note "About the code in this guide"
    Examples follow the official Camel 4 documentation. Run each one and adjust to your exact Camel version; component options occasionally change between releases. The official reference is always [camel.apache.org/components](https://camel.apache.org/components/).

## Official references

- [Camel documentation](https://camel.apache.org/docs/)
- [Component reference](https://camel.apache.org/components/)
- [Camel JBang / CLI manual](https://camel.apache.org/manual/camel-jbang.html)
- [Enterprise Integration Patterns](https://camel.apache.org/components/next/eips/enterprise-integration-patterns.html)
