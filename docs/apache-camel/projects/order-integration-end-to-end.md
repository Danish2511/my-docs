# End-to-End: Order Integration Service

You will build a realistic service in three stages, using everything from the earlier chapters.

**The requirement**

> Partners `POST` an order as JSON. Reject invalid orders. Send valid orders to Kafka: orders above 1000 go to a priority topic. A second route archives every order to a file. Anything that fails repeatedly is parked for inspection.

```mermaid
flowchart LR
    P[Partner] -- "POST /orders" --> API["orders-api<br/>platform-http"]
    API --> PROC["orders-process<br/>validate, route"]
    PROC -- "total > 1000" --> K1[("Kafka<br/>orders-priority")]
    PROC -- otherwise --> K2[("Kafka<br/>orders")]
    K1 --> ARC["orders-archive"]
    K2 --> ARC
    ARC --> F[("data/archive/*.json")]
    PROC -. fails .-> DLQ[("data/dead/*.json")]
    PROC -. invalid .-> R400[400 response]
```

!!! info "Sample order"
    Save as `order.json`:
    ```json
    {"id": "A-1001", "customer": "ACME", "total": 1250.50}
    ```

## Stage 1: Prototype with the CLI (no Kafka needed)

Create `orders.yaml`. Files stand in for Kafka so you can try the logic immediately.

```yaml
- route:
    id: orders-api
    from:
      uri: platform-http:/orders
      parameters:
        httpMethodRestrict: POST
      steps:
        - setHeader:
            name: orderId
            jsonpath: "$.id"
        - setHeader:
            name: total
            jsonpath: "$.total"
        - choice:
            when:
              - simple: "${header.total} > 1000"
                steps:
                  - log: "HIGH value order ${header.orderId} (${header.total})"
                  - setHeader:
                      name: CamelFileName
                      simple: "${header.orderId}.json"
                  - to: "file:data/priority"
            otherwise:
              steps:
                - log: "Normal order ${header.orderId} (${header.total})"
                - setHeader:
                    name: CamelFileName
                    simple: "${header.orderId}.json"
                - to: "file:data/standard"
        - setHeader:
            name: CamelHttpResponseCode
            constant: 202
        - setBody:
            constant: '{"status":"accepted"}'
```

Run and test:

```bash
camel run orders.yaml --dev
```

In a second terminal:

```bash
curl -i -X POST http://localhost:8080/orders -H "Content-Type: application/json" -d @order.json
```

Expected: `202 Accepted`, a log line `HIGH value order A-1001`, and a file `data/priority/A-1001.json`. Change `total` to `50` and it lands in `data/standard`.

!!! tip "What you proved"
    The routing rule works. Next, swap the files for real Kafka.

## Stage 2: Use Kafka

Start a broker:

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
```

Replace each `file:` endpoint with a Kafka topic. Add `application.properties` beside the route:

```properties
camel.component.kafka.brokers=localhost:9092
```

```text
- to: "kafka:orders-priority"      # was  - to: "file:data/priority"
- to: "kafka:orders"               # was  - to: "file:data/standard"
```

Remove the `setHeader CamelFileName` steps in front of them; they are only needed for files.

Watch the topic with a second route in `archive.yaml`:

```yaml
- route:
    id: orders-archive
    from:
      uri: kafka:orders,orders-priority
      parameters:
        groupId: order-archiver
        autoOffsetReset: earliest
      steps:
        - log: "Archiving ${header[kafka.TOPIC]}: ${body}"
```

```bash
camel run orders.yaml archive.yaml application.properties --dev
```

## Stage 3: The production version (Spring Boot, Java DSL)

Create the project as in [Spring Boot project from scratch](spring-boot-project.md) (or `camel export orders.yaml --runtime=spring-boot` and replace the routes). Add these dependencies beside the starter:

```xml
<dependency><groupId>org.apache.camel.springboot</groupId><artifactId>camel-platform-http-starter</artifactId></dependency>
<dependency><groupId>org.apache.camel.springboot</groupId><artifactId>camel-jackson-starter</artifactId></dependency>
<dependency><groupId>org.apache.camel.springboot</groupId><artifactId>camel-kafka-starter</artifactId></dependency>
<dependency><groupId>org.apache.camel.springboot</groupId><artifactId>camel-file-starter</artifactId></dependency>
<dependency><groupId>org.apache.camel.springboot</groupId><artifactId>camel-direct-starter</artifactId></dependency>
<dependency><groupId>org.apache.camel.springboot</groupId><artifactId>camel-log-starter</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
```

### Project layout

```text
order-service/
  pom.xml
  src/main/java/com/example/orders/
      OrderServiceApplication.java
      Order.java
      InvalidOrderException.java
      OrderValidator.java
      OrderApiRoutes.java
      OrderArchiveRoute.java
  src/main/resources/application.properties
  src/test/java/com/example/orders/OrderApiRoutesTest.java
```

### `Order.java`

```java
package com.example.orders;

public class Order {
    private String id;
    private String customer;
    private double total;

    public String getId() { return id; }
    public void setId(String id) { this.id = id; }
    public String getCustomer() { return customer; }
    public void setCustomer(String customer) { this.customer = customer; }
    public double getTotal() { return total; }
    public void setTotal(double total) { this.total = total; }
}
```

### `InvalidOrderException.java` and `OrderValidator.java`

```java
package com.example.orders;

public class InvalidOrderException extends RuntimeException {
    public InvalidOrderException(String message) { super(message); }
}
```

```java
package com.example.orders;

import org.springframework.stereotype.Component;

@Component("orderValidator")
public class OrderValidator {

    public void validate(Order order) {
        if (order.getId() == null || order.getId().isBlank()) {
            throw new InvalidOrderException("id is required");
        }
        if (order.getCustomer() == null || order.getCustomer().isBlank()) {
            throw new InvalidOrderException("customer is required");
        }
        if (order.getTotal() <= 0) {
            throw new InvalidOrderException("total must be greater than zero");
        }
    }
}
```

A `void` bean method leaves the body unchanged, so the `Order` continues down the route.

### `OrderApiRoutes.java`

```java
package com.example.orders;

import org.apache.camel.Exchange;
import org.apache.camel.LoggingLevel;
import org.apache.camel.builder.RouteBuilder;
import org.apache.camel.model.dataformat.JsonLibrary;
import org.springframework.stereotype.Component;

@Component
public class OrderApiRoutes extends RouteBuilder {

    @Override
    public void configure() {

        // 1. last resort: retry transient failures, then park the ORIGINAL message
        errorHandler(deadLetterChannel("direct:dead-letter")
                .maximumRedeliveries(3)
                .redeliveryDelay(1000)
                .useOriginalMessage());

        // 2. bad data: no retry, answer the caller with 400
        onException(InvalidOrderException.class)
                .maximumRedeliveries(0)
                .handled(true)
                .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(400))
                .setHeader(Exchange.CONTENT_TYPE, constant("application/json"))
                .setBody(simple("{\"error\":\"${exception.message}\"}"));

        // transport: thin route, no logic
        from("platform-http:/orders?httpMethodRestrict=POST")
                .routeId("orders-api")
                .to("direct:process-order");

        // logic: easy to test without HTTP or Kafka
        from("direct:process-order")
                .routeId("orders-process")
                .unmarshal().json(JsonLibrary.Jackson, Order.class)
                .bean("orderValidator", "validate")
                .setHeader("kafka.KEY", simple("${body.id}"))
                .choice()
                    .when(simple("${body.total} > 1000"))
                        .log("HIGH value order ${body.id}")
                        .marshal().json(JsonLibrary.Jackson)
                        .to("kafka:orders-priority")
                    .otherwise()
                        .log("Normal order ${body.id}")
                        .marshal().json(JsonLibrary.Jackson)
                        .to("kafka:orders")
                .end()
                .setHeader(Exchange.HTTP_RESPONSE_CODE, constant(202))
                .setHeader(Exchange.CONTENT_TYPE, constant("application/json"))
                .setBody(constant("{\"status\":\"accepted\"}"));

        // parked messages
        from("direct:dead-letter")
                .routeId("dead-letter")
                .log(LoggingLevel.ERROR, "PARKED ${exchangeId}: ${exception.message}")
                .setHeader(Exchange.FILE_NAME, simple("${exchangeId}.json"))
                .to("file:data/dead");
    }
}
```

### `OrderArchiveRoute.java`

```java
package com.example.orders;

import org.apache.camel.Exchange;
import org.apache.camel.builder.RouteBuilder;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

@Component
@ConditionalOnProperty(name = "app.archive.enabled", havingValue = "true", matchIfMissing = true)
public class OrderArchiveRoute extends RouteBuilder {

    @Override
    public void configure() {
        from("kafka:orders,orders-priority?groupId=order-archiver&autoOffsetReset=earliest")
                .routeId("orders-archive")
                .log("Archiving ${header[kafka.TOPIC]} key=${header[kafka.KEY]}")
                .setHeader(Exchange.FILE_NAME, simple("${header[kafka.KEY]}.json"))
                .to("file:data/archive");
    }
}
```

### `application.properties`

```properties
camel.main.name=order-service
server.port=8080

# override with the KAFKA_BROKERS environment variable in containers
camel.component.kafka.brokers=${KAFKA_BROKERS:localhost:9092}
```

### Run and try it

```bash
mvn spring-boot:run
```

```bash
# valid, high value -> 202, topic orders-priority
curl -i -X POST http://localhost:8080/orders -H "Content-Type: application/json" -d @order.json

# invalid -> 400
curl -i -X POST http://localhost:8080/orders -H "Content-Type: application/json" -d "{\"id\":\"A-2\",\"customer\":\"\",\"total\":10}"
```

The valid order appears under `data/archive/A-1001.json`.

### Test: `OrderApiRoutesTest.java`

```java
package com.example.orders;

import org.apache.camel.EndpointInject;
import org.apache.camel.ProducerTemplate;
import org.apache.camel.component.mock.MockEndpoint;
import org.apache.camel.test.spring.junit5.CamelSpringBootTest;
import org.apache.camel.test.spring.junit5.MockEndpointsAndSkip;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

@CamelSpringBootTest
@SpringBootTest(properties = "app.archive.enabled=false")
@MockEndpointsAndSkip("kafka:*")
class OrderApiRoutesTest {

    @Autowired ProducerTemplate template;

    @EndpointInject("mock:kafka:orders-priority") MockEndpoint priority;
    @EndpointInject("mock:kafka:orders") MockEndpoint normal;

    @Test
    void highValueOrderGoesToPriorityTopic() throws Exception {
        priority.expectedMessageCount(1);
        normal.expectedMessageCount(0);

        template.sendBody("direct:process-order",
                "{\"id\":\"A-1\",\"customer\":\"ACME\",\"total\":5000}");

        MockEndpoint.assertIsSatisfied(priority, normal);
    }

    @Test
    void normalOrderGoesToOrdersTopic() throws Exception {
        normal.expectedMessageCount(1);
        priority.expectedMessageCount(0);

        template.sendBody("direct:process-order",
                "{\"id\":\"A-2\",\"customer\":\"ACME\",\"total\":50}");

        MockEndpoint.assertIsSatisfied(priority, normal);
    }
}
```

`app.archive.enabled=false` keeps the Kafka consumer route out of the test so it does not try to connect to a broker. The mock endpoint names (`mock:kafka:orders`) follow Camel's naming for mocked endpoints; if your version names them differently, the test log lists the mocked endpoints at startup.

Add a unit test for `OrderValidator` as a plain JUnit test; it needs no Camel.

## What you used

| Chapter | Where it appears |
|---|---|
| Routes and endpoints | `platform-http`, `direct`, `kafka`, `file` |
| Exchange and message | `kafka.KEY` header, body replaced with the response |
| Simple language | `${body.total} > 1000`, file names |
| Data formats | `unmarshal` / `marshal` JSON |
| EIPs | Content-Based Router (`choice`), Dead Letter Channel |
| Error handling | `onException` for bad data, DLC with retries for the rest |
| Testing | Mock endpoints replacing Kafka |

## Where to go next

- [Package it in Docker and deploy to AKS](../deployment/index.md)
- [Add health checks and metrics](../deployment/monitoring.md)
- Extend it: write the dead-letter files to a Kafka topic `orders.dlq`, or enrich each order with a customer lookup ([EIP: enrich](../core-concepts/enterprise-integration-patterns.md)).
