# Enterprise Integration Patterns (EIPs)

EIPs are named, proven solutions to common integration problems (from the book *Enterprise Integration Patterns*). Camel implements them as route steps, so you compose them instead of coding them.

| Problem | Pattern | Camel step |
|---|---|---|
| Send messages to different places based on content | Content-Based Router | `choice` |
| Drop messages you do not want | Message Filter | `filter` |
| Process each item of a list | Splitter | `split` |
| Combine many messages into one | Aggregator | `aggregate` |
| Send a copy elsewhere without affecting the flow | Wire Tap | `wireTap` |
| Send the same message to several places | Multicast | `multicast` |
| Decide the destinations at runtime | Recipient List | `recipientList` |
| Add data from another system | Content Enricher | `enrich`, `pollEnrich` |
| Ignore duplicates | Idempotent Consumer | `idempotentConsumer` |
| Limit the rate | Throttler | `throttle` |
| Stop calling a failing service | Circuit Breaker | `circuitBreaker` |
| Park messages that keep failing | Dead Letter Channel | [Error handling](../error-handling/index.md) |

## Content-Based Router: `choice`

=== "YAML"

    ```yaml
    - route:
        from:
          uri: direct:route-order
          steps:
            - choice:
                when:
                  - simple: "${header.type} == 'express'"
                    steps:
                      - to:
                          uri: log:express
                  - simple: "${header.type} == 'bulk'"
                    steps:
                      - to:
                          uri: log:bulk
                otherwise:
                  steps:
                    - to:
                        uri: log:standard
    ```

=== "Java"

    ```java
    from("direct:route-order")
        .choice()
            .when(simple("${header.type} == 'express'")).to("log:express")
            .when(simple("${header.type} == 'bulk'")).to("log:bulk")
            .otherwise().to("log:standard")
        .end();
    ```

## Message Filter: `filter`

Only messages that match continue.

```yaml
- filter:
    simple: "${body} contains 'ERROR'"
    steps:
      - to:
          uri: log:errors
```

```java
.filter(simple("${body} contains 'ERROR'"))
    .to("log:errors")
.end()
```

## Splitter: `split`

=== "YAML"

    ```yaml
    - split:
        tokenize:
          token: "\n"
        steps:
          - log: "Line: ${body}"
    ```

=== "Java"

    ```java
    from("file:inbox")
        .split(body().tokenize("\n"))
            .log("Line: ${body}")
        .end();
    ```

Useful options: `.streaming()` for large files, `.parallelProcessing()` to process parts concurrently, `.stopOnException()` to stop at the first failure.

## Aggregator: `aggregate`

Collect related messages and release them together, for example 10 lines or whatever arrives in 5 seconds:

```java
from("direct:lines")
    .aggregate(header("batchId"), new GroupedBodyAggregationStrategy())
        .completionSize(10)
        .completionTimeout(5000)
    .log("Batch of ${body.size()} lines")
    .to("direct:process-batch");
```

The first argument says **which messages belong together** (the correlation key); the strategy says **how to combine them**.

## Wire Tap: `wireTap`

Send a copy for auditing without slowing or breaking the main flow:

```java
.wireTap("kafka:audit")
.to("direct:main-flow")
```

## Multicast and Recipient List

```java
// always the same destinations
.multicast().to("kafka:orders", "file:archive").end()

// destinations decided per message
.recipientList(simple("kafka:${header.region}-orders"))
```

## Content Enricher: `enrich`

Call another system and merge the answer into the message:

```java
.enrich("http://customers.internal/api/customer/${header.customerId}",
        (original, resource) -> {
            original.getMessage().setHeader("customerName",
                resource.getMessage().getBody(String.class));
            return original;
        })
```

## Idempotent Consumer

Skip messages already seen, for example a repeated order id:

```java
.idempotentConsumer(header("orderId"),
        MemoryIdempotentRepository.memoryIdempotentRepository(1000))
    .to("direct:process")
.end()
```

For production, use a persistent repository (database, Kafka or Redis) so duplicates are still detected after a restart.

## Throttler and Circuit Breaker

```java
.throttle(10).timePeriodMillis(1000)      // at most 10 per second
    .to("http://partner.example.com/api")
.end()
```

```java
.circuitBreaker()                          // needs camel-resilience4j
    .to("http://partner.example.com/api")
.onFallback()
    .setBody().constant("service unavailable")
.end()
```

!!! tip "Pick the pattern first, then the step"
    When you meet a problem, ask *"which EIP is this?"* The [Camel EIP list](https://camel.apache.org/components/next/eips/enterprise-integration-patterns.html) shows the exact step and options.

Next: [Building Routes](../route-development/index.md).
