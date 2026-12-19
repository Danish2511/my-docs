# Camel Cheat Sheet

## CLI

```bash
camel init hello.yaml               # create a sample route
camel run hello.yaml                # run
camel run hello.yaml --dev          # live reload
camel run *                         # run all route files in the folder
camel ps                            # running integrations
camel get route                     # routes and counters
camel log                           # follow logs
camel stop                          # stop
camel export hello.yaml --runtime=spring-boot --gav=com.example:app:1.0.0 --dir=../app
camel self-update                   # update the CLI
camel version
```

## Route skeleton

=== "YAML"

    ```yaml
    - route:
        id: my-route
        from:
          uri: timer:tick
          parameters:
            period: 5000
          steps:
            - setBody:
                simple: "Hello ${routeId}"
            - log: "${body}"
            - to: "log:out"
    ```

=== "Java"

    ```java
    from("timer:tick?period=5000")
        .routeId("my-route")
        .setBody(simple("Hello ${routeId}"))
        .log("${body}")
        .to("log:out");
    ```

## Endpoint URIs

| URI | Meaning |
|---|---|
| `timer:name?period=5000` | Every 5 s |
| `direct:name` | Call another route |
| `seda:name` | In-memory async queue |
| `file:folder?noop=true` | Read files, leave them |
| `file:folder?move=done&moveFailed=error` | Read, then move |
| `file:out?fileName=x.txt` | Write a file |
| `sftp:host:22/dir?username=u&password=RAW(p)` | SFTP |
| `platform-http:/path?httpMethodRestrict=POST` | Expose HTTP |
| `https://host/path?throwExceptionOnFailure=false` | Call HTTP |
| `kafka:topic?brokers=h:9092&groupId=g&autoOffsetReset=earliest` | Kafka |
| `sql:select ... where x=:#x?dataSource=#ds` | SQL |
| `log:name` | Log |
| `mock:name` | Test assertions |

## Simple language

| | |
|---|---|
| `${body}`, `${bodyAs(String)}` | Body |
| `${header.x}`, `${header[a.b]}` | Header |
| `${exchangeProperty.x}` | Property |
| `${body.field}` | POJO getter |
| `${date:now:yyyy-MM-dd}` | Date |
| `${exchangeId}`, `${routeId}`, `${uuid}` | Ids |
| `${exception.message}` | Error text |
| `${env:NAME}`, `${sys:name}` | Environment, system property |
| `==  !=  >  <  >=  <=  contains  regex  in` | Operators |
| `{{property.key}}` | Startup property placeholder |

## Common steps

| Task | Java DSL | YAML |
|---|---|---|
| Set body | `.setBody(simple("..."))` | `setBody: simple:` |
| Set header | `.setHeader("k", simple("..."))` | `setHeader: name: k` |
| Log | `.log("...")` | `log: "..."` |
| Convert type | `.convertBodyTo(String.class)` | `convertBodyTo: type: String` |
| Parse JSON | `.unmarshal().json(JsonLibrary.Jackson)` | `unmarshal: json: library: Jackson` |
| Make JSON | `.marshal().json(JsonLibrary.Jackson)` | `marshal: json: library: Jackson` |
| Branch | `.choice().when(...).to(...).otherwise()...end()` | `choice: when: [...] otherwise:` |
| Filter | `.filter(simple("...")).to(...).end()` | `filter: simple:` |
| Loop over items | `.split(body().tokenize("\n")).to(...).end()` | `split: tokenize:` |
| Call bean | `.bean("name", "method")` | `bean: ref: name method:` |
| Custom code | `.process(ex -> ...)` | (use a bean) |
| Remove headers | `.removeHeaders("Camel*")` | `removeHeaders: pattern:` |
| Copy elsewhere | `.wireTap("direct:audit")` | `wireTap: uri:` |

## Error handling

```java
errorHandler(deadLetterChannel("direct:dead").maximumRedeliveries(3)
        .redeliveryDelay(1000).useOriginalMessage());

onException(IllegalArgumentException.class)
    .maximumRedeliveries(0).handled(true).to("direct:bad-data");

.doTry().to("direct:risky").doCatch(Exception.class).log("${exception.message}").end()
```

## Useful headers

| Header | Meaning |
|---|---|
| `CamelFileName` | File name (read and write) |
| `CamelHttpResponseCode` | HTTP status (read from a call, set for a reply) |
| `CamelHttpMethod` | HTTP verb for an outgoing call |
| `Content-Type` | MIME type |
| `kafka.KEY`, `kafka.TOPIC`, `kafka.PARTITION`, `kafka.OFFSET` | Kafka metadata |
| `CamelRedeliveryCounter` | Retry count |

## Spring Boot essentials

```properties
camel.main.name=my-app
camel.main.run-controller=true                 # only when no web server
camel.component.kafka.brokers=${KAFKA_BROKERS:localhost:9092}
```

```java
@Component
public class MyRoutes extends RouteBuilder { ... }
```

One `camel-<name>-starter` per component; Camel BOM before Spring Boot BOM.

## Test

```java
@CamelSpringBootTest @SpringBootTest @MockEndpointsAndSkip("kafka:*")
class T {
  @Autowired ProducerTemplate template;
  @EndpointInject("mock:kafka:orders") MockEndpoint m;
  @Test void x() throws Exception {
    m.expectedMessageCount(1);
    template.sendBody("direct:start", "...");
    m.assertIsSatisfied();
  }
}
```
