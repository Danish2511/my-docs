# Prerequisites

## Required

| Tool | Version | Why |
|---|---|---|
| **Java (JDK)** | **21 or later** | The Camel CLI installer needs Java 21+. Camel 4.22 LTS itself runs on Java 17+. |
| **Internet access** | | First runs download Camel components from Maven Central |

Check Java:

```bash
java -version
```

You should see `21` or higher. If not, install a JDK, for example [Eclipse Temurin](https://adoptium.net/) or the Microsoft Build of OpenJDK, then open a **new** terminal.

## Optional, needed later

| Tool | Needed from | Why |
|---|---|---|
| **Maven 3.9+** | [Projects](../projects/index.md) | Build the Spring Boot version |
| **Docker Desktop** | [Kafka](../components/kafka.md) | Run a local Kafka broker |
| **kubectl and Azure CLI** | [Deployment](../deployment/index.md) | Deploy to Kubernetes / AKS |
| **VS Code** with the *Extension Pack for Apache Camel* | any time | Route editing, completion, YAML validation |
| **Postman or curl** | [HTTP](../components/http-and-rest.md) | Call your routes |

## Which Camel version?

Camel releases often. Pick by purpose:

| Release line | Use for |
|---|---|
| **LTS (4.22.x)** | Production services. Receives fixes for about a year. |
| **Latest (4.24.x)** | Learning and trying new features |

For this guide any 4.x release works. Check the current lines on the [download page](https://camel.apache.org/download/).

!!! warning "Java 17 vs 21"
    A production service on Camel 4.22 LTS may run on Java 17, but the CLI you use for learning needs Java 21. Installing Java 21 once covers both.

## Corporate network note

If you work behind a company proxy, Maven Central may be blocked. Ask your team for the approved proxy or internal mirror and see [Troubleshooting](../reference/troubleshooting.md).

Next: [Install the Camel CLI](install-camel-cli.md).
