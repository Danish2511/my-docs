# Building Routes

Camel routes can be written in several **DSLs** (domain-specific languages). They describe the same routes; pick the one that fits.

| DSL | Best for | File |
|---|---|---|
| **[YAML DSL](yaml-dsl.md)** | Quick prototypes, CLI, simple flows, configuration-style routes | `.yaml` |
| **[Java DSL](java-dsl.md)** | Real applications: full IDE support, refactoring, unit tests | `.java` |
| **XML DSL** | Existing Spring/Blueprint XML projects | `.xml` |

!!! tip "Recommendation"
    Prototype in **YAML** with the CLI. Build production services with the **Java DSL** on Spring Boot. Both examples are shown side by side throughout this guide, so you can switch freely.

## The same route in both

=== "YAML"

    ```yaml
    - route:
        id: greet
        from:
          uri: timer:greet
          parameters:
            period: 5000
          steps:
            - setBody:
                simple: "Hello at ${date:now:HH:mm:ss}"
            - log: "${body}"
    ```

=== "Java"

    ```java
    public class GreetRoute extends RouteBuilder {
        @Override
        public void configure() {
            from("timer:greet?period=5000")
                .routeId("greet")
                .setBody(simple("Hello at ${date:now:HH:mm:ss}"))
                .log("${body}");
        }
    }
    ```

Pages in this section:

- [Java DSL](java-dsl.md)
- [YAML DSL](yaml-dsl.md)
