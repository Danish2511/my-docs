# Data Formats and Type Converters

Real integrations change the *shape* of data: JSON to a Java object, CSV to lines, XML to JSON. Camel has two tools for it.

## Type converters (automatic)

Camel converts between common Java types for you, so `String`, `byte[]`, `InputStream`, `File` and numbers mostly just work.

```java
.convertBodyTo(String.class)       // explicit conversion
```

```yaml
- convertBodyTo:
    type: String
```

Use `convertBodyTo(String.class)` after reading a **stream** (HTTP response, large file) if you need to read the body more than once.

## Data formats (marshal and unmarshal)

| Direction | Name | Meaning |
|---|---|---|
| Text/bytes to object | **unmarshal** | Parse incoming data |
| Object to text/bytes | **marshal** | Produce outgoing data |

```mermaid
flowchart LR
    A["JSON text"] -- unmarshal --> B["Java object / Map"]
    B -- marshal --> C["JSON text"]
```

### JSON

Needs `camel-jackson` (CLI adds it automatically).

=== "YAML"

    ```yaml
    - unmarshal:
        json:
          library: Jackson
    # ... work with the data ...
    - marshal:
        json:
          library: Jackson
    ```

=== "Java (to a class)"

    ```java
    .unmarshal().json(JsonLibrary.Jackson, Order.class)
    // ... work with the Order ...
    .marshal().json(JsonLibrary.Jackson)
    ```

Without a class, JSON becomes a `Map` (objects) or `List` (arrays).

```java
.unmarshal().json(JsonLibrary.Jackson)
.log("Customer is ${body[customer]}")
```

### CSV

Needs `camel-csv`.

```java
from("file:inbox?include=.*\\.csv")
    .unmarshal().csv()                // body becomes List<List<String>>
    .split(body())                    // one row at a time
        .log("Row: ${body}")
    .end();
```

### XML and others

| Format | DSL |
|---|---|
| XML to POJO (JAXB) | `.unmarshal().jaxb()` |
| XML to POJO (Jackson) | `.unmarshal().jacksonXml(Order.class)` |
| Compress | `.marshal().gzipDeflater()` |
| Base64 | `.marshal().base64()` |

## Picking values without a class

When you only need one or two values, skip the POJO and read them directly:

```yaml
- setHeader:
    name: customer
    jsonpath: "$.customer"
- log: "Customer = ${header.customer}"
```

## Transforming

| Need | Use |
|---|---|
| Replace body with a text built from values | `setBody` with Simple |
| Same, by name | `transform` |
| Complex mapping | A bean method that returns the new object |
| XML to XML | `xslt:` component |

```java
.transform().simple("Order ${body.id} for ${body.customer}")
```

!!! tip "Keep mapping in Java for complex cases"
    Long chains of Simple expressions get hard to read. When a mapping has more than a few fields, move it to a small bean class that is easy to unit test.

Next: [Enterprise Integration Patterns](enterprise-integration-patterns.md).
