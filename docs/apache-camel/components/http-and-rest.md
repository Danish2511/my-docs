# HTTP and REST

Two directions: **exposing** an HTTP endpoint (consumer) and **calling** one (producer).

## Expose an endpoint: `platform-http`

`platform-http` serves HTTP using the runtime's own web server (Vert.x in the CLI, Spring's web server in Spring Boot).

=== "YAML"

    ```yaml
    - route:
        from:
          uri: platform-http:/hello
          parameters:
            httpMethodRestrict: GET
          steps:
            - setBody:
                simple: "Hello ${header.name}"
    ```

=== "Java"

    ```java
    from("platform-http:/hello?httpMethodRestrict=GET")
        .setBody(simple("Hello ${header.name}"));
    ```

Run with `camel run hello.yaml`, then:

```bash
curl "http://localhost:8080/hello?name=Danish"
```

Query parameters arrive as **headers**; the request body arrives as the **body**. The last body of the route becomes the **response**.

### Control the response

```java
.setHeader(Exchange.HTTP_RESPONSE_CODE, constant(201))
.setHeader(Exchange.CONTENT_TYPE, constant("application/json"))
.setBody(constant("{\"status\":\"created\"}"))
```

```yaml
- setHeader:
    name: CamelHttpResponseCode
    constant: 201
- setHeader:
    name: Content-Type
    constant: application/json
```

### REST DSL

REST DSL declares the URL and verb separately from the logic:

```java
restConfiguration().component("platform-http");

rest("/orders")
    .get("/{id}").to("direct:get-order")
    .post().consumes("application/json").to("direct:new-order");

from("direct:get-order")
    .setBody(simple("{\"id\":\"${header.id}\"}"));
```

Path parameters such as `{id}` arrive as headers.

## Call an API: `http`

```java
from("timer:poll?period=60000")
    .to("https://api.example.com/items?bridgeEndpoint=true&throwExceptionOnFailure=false")
    .log("Status ${header.CamelHttpResponseCode}, body ${body}");
```

```yaml
- to:
    uri: "https://api.example.com/items"
    parameters:
      throwExceptionOnFailure: false
```

### POST JSON

```java
from("direct:send-order")
    .setHeader(Exchange.HTTP_METHOD, constant("POST"))
    .setHeader(Exchange.CONTENT_TYPE, constant("application/json"))
    .to("https://api.example.com/orders");
```

| Option | Meaning |
|---|---|
| `throwExceptionOnFailure=false` | Do not throw on 4xx/5xx; inspect `CamelHttpResponseCode` yourself |
| `connectTimeout`, `socketTimeout` (via component config) | Avoid waiting forever |
| `httpMethod` | Set the verb in the URI instead of a header |
| `bridgeEndpoint=true` | Ignore the incoming `CamelHttpUri`/path headers when forwarding a request |

!!! warning "Headers and bodies from an incoming request are forwarded"
    If you call an API from a route that started with an HTTP request, Camel may pass the original headers (including `Authorization`) along. Clear what you do not want:

    ```java
    .removeHeaders("*")                     // then add only what you need
    .setHeader(Exchange.HTTP_METHOD, constant("GET"))
    ```

## Handling failures from an API

```java
.to("https://api.example.com/items?throwExceptionOnFailure=false")
.choice()
    .when(simple("${header.CamelHttpResponseCode} >= 400"))
        .log("API failed with ${header.CamelHttpResponseCode}")
        .to("direct:handle-failure")
    .otherwise()
        .unmarshal().json()
.end()
```

For retries and dead-letter handling see [Error Handling](../error-handling/index.md).

Next: [Apache Kafka](kafka.md).
