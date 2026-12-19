# YAML DSL

The YAML DSL writes routes as data. It is the quickest way to prototype with the Camel CLI.

## Structure

```yaml
- route:
    id: my-route
    from:
      uri: timer:tick
      parameters:
        period: 5000
      steps:
        - log: "tick"
        - to:
            uri: log:out
```

| Key | Meaning |
|---|---|
| `route` | One route (a file can hold several) |
| `id` | Route id |
| `from.uri` | The input endpoint |
| `from.parameters` | Endpoint options as key/values (or put `?a=b` in the URI) |
| `from.steps` | The list of steps |

!!! warning "YAML is indentation-sensitive"
    Use spaces, never tabs. A step is a list item (`-`). Nested steps are indented under `steps:`.

## Steps you will use

```yaml
# set body / headers / properties
- setBody:
    simple: "Hello ${header.name}"
- setBody:
    constant: "fixed text"
- setHeader:
    name: type
    constant: order
- setProperty:
    name: startedAt
    simple: "${date:now:HH:mm:ss}"

# log (short and long forms)
- log: "Body is ${body}"
- log:
    message: "Body is ${body}"
    loggingLevel: INFO

# send to an endpoint
- to:
    uri: kafka:orders
    parameters:
      brokers: localhost:9092
- to: "log:out"                  # short form

# convert and parse
- convertBodyTo:
    type: String
- unmarshal:
    json:
      library: Jackson
- marshal:
    json:
      library: Jackson
```

## Choice, filter, split

```yaml
- choice:
    when:
      - simple: "${header.type} == 'express'"
        steps:
          - to: "direct:express"
    otherwise:
      steps:
        - to: "direct:standard"

- filter:
    simple: "${body} contains 'ERROR'"
    steps:
      - log: "found error"

- split:
    tokenize:
      token: "\n"
    steps:
      - log: "line ${body}"
```

## Calling routes and beans

```yaml
- route:
    from:
      uri: direct:greet
      steps:
        - bean:
            ref: greeter
            method: hello

- beans:
    - name: greeter
      type: com.example.Greeter
```

`beans:` is a **top-level** element, outside any route. For beans defined in a Java class in the same folder, the CLI compiles and registers them when you run both files.

## Several routes in one file

```yaml
- route:
    id: producer
    from:
      uri: timer:gen
      parameters:
        period: 3000
      steps:
        - setBody:
            simple: "msg ${exchangeId}"
        - to: "direct:consumer"

- route:
    id: consumer
    from:
      uri: direct:consumer
      steps:
        - log: "received ${body}"
```

## Error handling

```yaml
- onException:
    exception:
      - java.io.IOException
    redeliveryPolicy:
      maximumRedeliveries: 3
      redeliveryDelay: 1000
    handled:
      constant: true
    steps:
      - log: "gave up: ${exception.message}"
```

More in [Error Handling](../error-handling/index.md).

## Settings: `application.properties`

Put `application.properties` next to your route files. `camel run` loads it automatically.

```properties
camel.component.kafka.brokers=localhost:9092
app.topic=orders
```

Use `{{app.topic}}` in URIs.

## YAML vs Java: which to use?

| | YAML | Java |
|---|---|---|
| Learning curve | Lowest | Medium |
| IDE help, refactoring, debugging | Basic | Excellent |
| Complex logic | Awkward | Natural |
| Unit tests | Possible | Easiest |
| Good for | Prototypes, CLI, small flows | Production services |

!!! tip "Validate as you type"
    Install the *Extension Pack for Apache Camel* in VS Code; it validates YAML routes against the Camel schema and offers completion.

Reference: [YAML DSL](https://camel.apache.org/components/others/yaml-dsl.html).

Next: [Components](../components/index.md).
