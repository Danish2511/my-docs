# Simple Language

**Simple** is Camel's built-in expression language. You use it to read values from the message and to write conditions, anywhere a route needs an expression.

```text
${body}   ${header.orderId}   ${exchangeProperty.total}
```

## Where it is used

```yaml
- setBody:
    simple: "Hello ${header.name}"          # build a value
- filter:
    simple: "${body} contains 'ERROR'"      # a condition
    steps:
      - log: "Found an error"
```

## Variables

| Expression | Meaning |
|---|---|
| `${body}` | The message body |
| `${bodyAs(String)}` | Body converted to a type |
| `${header.name}` | A header (also `${headers.name}` and `${header[name]}`) |
| `${headers}` | All headers |
| `${exchangeProperty.name}` | An exchange property |
| `${exchangeId}` | Unique id of the exchange |
| `${routeId}` | Id of the current route |
| `${id}` | Id of the message |
| `${exception.message}` | Message of the current error |
| `${env:HOME}` | Environment variable |
| `${sys:user.dir}` | Java system property |
| `${uuid}` | A random UUID |

!!! tip "Header names with dots"
    For names like `kafka.KEY` use brackets: `${header[kafka.KEY]}`.

## Functions

| Expression | Result |
|---|---|
| `${date:now:yyyy-MM-dd}` | Current date, formatted |
| `${date:now:yyyyMMdd-HHmmss}` | Timestamp suitable for file names |
| `${file:name}` | File name (with a file consumer) |
| `${file:onlyname.noext}` | File name without extension |
| `${random(1,100)}` | Random number from 1 to 99 |
| `${jsonpath($.customer.id)}` | Value from JSON (needs the `jsonpath` component) |
| `${body.total}` | Property of a Java body object (`getTotal()`) |
| `${body.items[0]}` | Element of a list or array in the body |

## Operators (conditions)

| Operator | Example |
|---|---|
| `==`, `!=` | `${header.type} == 'order'` |
| `>`, `>=`, `<`, `<=` | `${body.total} > 1000` |
| `contains`, `not contains` | `${body} contains 'ERROR'` |
| `regex` | `${header.CamelFileName} regex '.*\\.csv'` |
| `in` | `${header.region} in 'EU,UK,DE'` |
| `is` | `${body} is 'java.lang.String'` |
| `range` | `${header.age} range '18..65'` |
| `&&`, `\|\|` | `${header.a} == 1 && ${header.b} == 2` |
| null check | `${header.token} == null` |

## Property placeholders

Do not confuse `${...}` (Simple, evaluated **per message**) with `{{...}}` (configuration, resolved **at startup**):

```yaml
- to:
    uri: "kafka:{{app.topic}}"      # from application.properties
```

```properties
app.topic=orders
```

## Other expression languages

Simple is enough for most routes. Camel also supports `jsonpath`, `xpath`, `jq`, `groovy`, `constant` and `header` expressions.

=== "YAML"

    ```yaml
    - setHeader:
        name: customerId
        jsonpath: "$.customer.id"
    - setBody:
        constant: "done"
    ```

=== "Java"

    ```java
    .setHeader("customerId", jsonpath("$.customer.id"))
    .setBody(constant("done"))
    ```

## Try it

```yaml
- route:
    from:
      uri: timer:demo
      parameters:
        period: 2000
        repeatCount: 3
      steps:
        - setBody:
            simple: "run at ${date:now:HH:mm:ss}, id ${exchangeId}"
        - log: "${body}"
```

Reference: [Simple language manual](https://camel.apache.org/components/next/languages/simple-language.html).

Next: [Data Formats and Type Converters](data-formats-and-converters.md).
