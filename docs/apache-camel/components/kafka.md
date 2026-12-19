# Apache Kafka

The `camel-kafka` component produces to and consumes from Kafka topics.

```text
kafka:topicName?brokers=host1:9092,host2:9092&groupId=my-group
```

## Run a local broker

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:latest
```

This starts a single-node broker (KRaft mode, no ZooKeeper) reachable at `localhost:9092`.

## Produce

=== "YAML"

    ```yaml
    - route:
        from:
          uri: timer:gen
          parameters:
            period: 3000
          steps:
            - setBody:
                simple: '{"id":"${exchangeId}","total":250}'
            - to:
                uri: kafka:orders
                parameters:
                  brokers: localhost:9092
    ```

=== "Java"

    ```java
    from("timer:gen?period=3000")
        .setBody(simple("{\"id\":\"${exchangeId}\",\"total\":250}"))
        .to("kafka:orders?brokers=localhost:9092");
    ```

## Consume

=== "YAML"

    ```yaml
    - route:
        from:
          uri: kafka:orders
          parameters:
            brokers: localhost:9092
            groupId: order-reader
            autoOffsetReset: earliest
          steps:
            - log: "Got ${body} (key=${header[kafka.KEY]}, partition=${header[kafka.PARTITION]}, offset=${header[kafka.OFFSET]})"
    ```

=== "Java"

    ```java
    from("kafka:orders?brokers=localhost:9092&groupId=order-reader&autoOffsetReset=earliest")
        .log("Got ${body} key=${header[kafka.KEY]} partition=${header[kafka.PARTITION]}");
    ```

## Settings in one place

Put the broker once in `application.properties` so no route repeats it:

```properties
camel.component.kafka.brokers=localhost:9092
```

Then routes use just `kafka:orders?groupId=order-reader`.

## Important options

| Option | Meaning |
|---|---|
| `brokers` | Bootstrap servers `host:port,host:port` |
| `groupId` | Consumer group. **Set it explicitly**; otherwise Camel generates a new one each start. |
| `autoOffsetReset` | Where to start with no committed offset: `earliest` or `latest` (default `latest`) |
| `autoCommitEnable` | Commit offsets automatically (default true) |
| `allowManualCommit` | Commit yourself after successful processing |
| `breakOnFirstError` | Stop and re-read from the failed message instead of skipping it |
| `consumersCount` | Parallel consumers in one route (up to the partition count) |
| `maxPollRecords` | Records per poll |
| `securityProtocol`, `saslMechanism`, `saslJaasConfig` | Authentication (SASL/SSL) |

## Headers

| Header | Direction | Meaning |
|---|---|---|
| `kafka.KEY` | produce / consume | Message key. **Set it when ordering matters** (same key to the same partition). |
| `kafka.TOPIC` | consume | Topic the message came from |
| `kafka.PARTITION` | consume | Partition number |
| `kafka.OFFSET` | consume | Offset |
| `kafka.HEADERS` | consume | Kafka record headers |

Set a key when producing:

```java
.setHeader("kafka.KEY", simple("${body.customerId}"))
.to("kafka:orders")
```

## Secure cluster example (SASL_SSL)

```properties
camel.component.kafka.brokers=broker1:9093,broker2:9093
camel.component.kafka.security-protocol=SASL_SSL
camel.component.kafka.sasl-mechanism=PLAIN
camel.component.kafka.sasl-jaas-config=org.apache.kafka.common.security.plain.PlainLoginModule required username="${KAFKA_USER}" password="${KAFKA_PASSWORD}";
camel.component.kafka.ssl-truststore-location=/etc/kafka/truststore.jks
camel.component.kafka.ssl-truststore-password=${TRUSTSTORE_PASSWORD}
```

Keep the credentials in environment variables or a secret, never in the repository. Option names follow the [Kafka component reference](https://camel.apache.org/components/next/kafka-component.html); check them for your Camel version.

## Offsets and failures

By default the consumer commits offsets automatically, so a message that fails in your route may be skipped. For stricter behaviour:

```java
import org.apache.camel.component.kafka.KafkaConstants;
import org.apache.camel.component.kafka.consumer.KafkaManualCommit;

from("kafka:orders?groupId=billing&breakOnFirstError=true&autoCommitEnable=false&allowManualCommit=true")
    .routeId("billing")
    .to("direct:bill")
    .process(exchange -> {
        KafkaManualCommit manual = exchange.getMessage()
            .getHeader(KafkaConstants.MANUAL_COMMIT, KafkaManualCommit.class);
        if (manual != null) {
            manual.commit();
        }
    });
```

!!! tip "Simpler is often right"
    Start with defaults plus a [dead letter channel](../error-handling/index.md) that publishes failures to an `orders.dlq` topic. Move to manual commits only when you need exactly-controlled replay.

## Common problems

| Symptom | Cause / fix |
|---|---|
| No messages received | Wrong `groupId` already past the data: use `autoOffsetReset=earliest` with a **new** group id |
| `Connection refused` / `Bootstrap broker disconnected` | Wrong address, or the broker's *advertised listeners* are not reachable from your machine |
| Messages not ordered | Use a consistent `kafka.KEY` so related records share a partition |
| Body is not a String | The default serializer is a String/bytes serializer: `marshal().json()` or `convertBodyTo(String.class)` first |

Next: [SQL and databases](sql.md).
