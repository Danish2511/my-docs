# From Prototype to Project

You prototype with the **Camel CLI**. A real service needs a proper Maven project that builds, tests and ships. This chapter shows the path.

```mermaid
flowchart LR
    A["Prototype<br/>camel run orders.yaml"] --> B["Export<br/>camel export"] --> C["Maven project<br/>Spring Boot"] --> D["Test and build<br/>mvn verify"] --> E["Docker image"] --> F["Kubernetes / AKS"]
```

## Choose a runtime

| Runtime | Strengths | Choose when |
|---|---|---|
| **Spring Boot** | Huge ecosystem, familiar to Java teams, Actuator, Spring config | Most enterprise teams. **Used in this guide.** |
| **Quarkus** | Very fast startup, low memory, native images | Many small containers, serverless |
| **Camel Main** | Smallest, no Spring or Quarkus | Simple standalone apps |

## Two ways to get a project

### A. Export from your CLI prototype

```bash
camel export orders.yaml --runtime=spring-boot --gav=com.example:order-service:1.0.0 --dir=../order-service
cd ../order-service
mvn spring-boot:run
```

Camel generates the `pom.xml`, copies your routes, adds the right dependencies and writes `application.properties`. Check options for your version with `camel export --help`.

!!! tip "Recommended"
    Export first. Open the generated `pom.xml` to see the exact **Camel and Spring Boot versions** that are known to work together, then keep them.

### B. Create the project by hand

Useful for understanding what is inside. See [Spring Boot project from scratch](spring-boot-project.md).

## What is in this chapter

1. [Spring Boot project from scratch](spring-boot-project.md): the project layout, `pom.xml`, first route.
2. [End-to-end: Order Integration service](order-integration-end-to-end.md): REST to Kafka to file archive, with error handling and tests, built in three stages.
