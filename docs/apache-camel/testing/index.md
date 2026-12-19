# Testing Routes

You can test a route without Kafka, HTTP or a database by sending messages in and replacing outputs with **mock endpoints**.

## The idea

```mermaid
flowchart LR
    T[Test] -- sends --> A["direct:start"] --> R[Route under test] --> M["mock:result<br/>assert here"]
```

- Send a message to the route's entry point with a `ProducerTemplate`.
- Replace real outputs (Kafka, HTTP) with `mock:` endpoints.
- Assert what arrived.

!!! tip "Design for testing"
    Put logic in a `direct:` route and keep transport (`platform-http`, `kafka`) in a thin route in front of it. Tests then start at `direct:` with no infrastructure. See [Routes and Endpoints](../core-concepts/routes-and-endpoints.md).

## Dependencies

| Style | Artifact |
|---|---|
| Plain Camel + JUnit 5 | `org.apache.camel:camel-test-junit5` (test scope) |
| Spring Boot + JUnit 5 | `org.apache.camel:camel-test-spring-junit5` (test scope) |

## Plain Camel test

```java
import org.apache.camel.RoutesBuilder;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.component.mock.MockEndpoint;
import org.apache.camel.test.junit5.CamelTestSupport;
import org.junit.jupiter.api.Test;

class GreetingRouteTest extends CamelTestSupport {

    @Override
    protected RoutesBuilder createRouteBuilder() {
        return new RouteBuilder() {
            @Override
            public void configure() {
                from("direct:start")
                    .transform().simple("Hello ${body}")
                    .to("mock:result");
            }
        };
    }

    @Test
    void greetsByName() throws Exception {
        MockEndpoint mock = getMockEndpoint("mock:result");
        mock.expectedBodiesReceived("Hello Danish");

        template.sendBody("direct:start", "Danish");

        mock.assertIsSatisfied();
    }
}
```

`template` is a `ProducerTemplate` provided by `CamelTestSupport`.

## Useful mock expectations

```java
mock.expectedMessageCount(2);
mock.expectedBodiesReceived("a", "b");
mock.expectedHeaderReceived("type", "order");
mock.message(0).body().contains("ACME");
mock.setResultWaitTime(5000);            // allow time for async routes
```

## Replace real endpoints in an existing route

Test the **real** route class but swap `kafka:` for a mock using `AdviceWith`:

```java
@Override
public boolean isUseAdviceWith() { return true; }

@Test
void routesHighValueOrders() throws Exception {
    AdviceWith.adviceWith(context, "orders-process", route -> {
        route.replaceFromWith("direct:start");           // start from a direct endpoint
        route.mockEndpointsAndSkip("kafka:*");           // mock and skip all Kafka outputs
    });
    context.start();

    MockEndpoint priority = getMockEndpoint("mock:kafka:orders-priority");
    priority.expectedMessageCount(1);

    template.sendBody("direct:start", "{\"id\":\"A-1\",\"customer\":\"ACME\",\"total\":5000}");

    priority.assertIsSatisfied();
}
```

`"orders-process"` is the **route id**, another reason to always set `routeId`. Package and method names can differ slightly between Camel releases; check the [testing manual](https://camel.apache.org/manual/testing.html).

## Spring Boot test

```java
import org.apache.camel.EndpointInject;
import org.apache.camel.ProducerTemplate;
import org.apache.camel.component.mock.MockEndpoint;
import org.apache.camel.test.spring.junit5.CamelSpringBootTest;
import org.apache.camel.test.spring.junit5.MockEndpointsAndSkip;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.junit.jupiter.api.Test;

@CamelSpringBootTest
@SpringBootTest
@MockEndpointsAndSkip("kafka:*")
class OrderRouteTest {

    @Autowired ProducerTemplate template;

    @EndpointInject("mock:kafka:orders-priority")
    MockEndpoint priority;

    @Test
    void highValueOrderGoesToPriorityTopic() throws Exception {
        priority.expectedMessageCount(1);

        template.sendBody("direct:process-order",
            "{\"id\":\"A-1\",\"customer\":\"ACME\",\"total\":5000}");

        priority.assertIsSatisfied();
    }
}
```

A complete version is built in the [end-to-end project](../projects/order-integration-end-to-end.md).

## Unit-test your beans separately

Validators, mappers and services are plain Java. Test them with ordinary JUnit, no Camel needed. That is why complex logic belongs in beans rather than long inline lambdas.

## Test checklist

- [ ] Happy path: the expected output arrives
- [ ] Each branch of a `choice` (and the `otherwise`)
- [ ] Bad input goes to the dead letter / error path
- [ ] Headers you set are present
- [ ] Nothing leaks: `mock.expectedMessageCount(0)` on branches that must not fire

Next: [Real Project](../projects/index.md).
