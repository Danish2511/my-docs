# YAML DSL

Camel YAML DSL lets you define routes in YAML rather than Java or XML. It is useful when you want route definitions to be declarative and easy to review.

Example:

```yaml
- route:
    id: orders-route
    from:
      uri: "direct:orders"
      steps:
        - log: "Received order: ${body}"
        - to:
            uri: "direct:validate-order"
```

Run a YAML route using Camel CLI:

```powershell
camel run orders.yaml
```

## When to use YAML DSL

- Route definitions should be declarative.
- You want a compact route file.
- You are using Camel CLI or a runtime that supports YAML DSL.

YAML DSL support and available steps depend on the Camel runtime and dependencies. Consult the official reference for exact syntax.

Official reference: [YAML DSL](https://camel.apache.org/components/next/others/yaml-dsl.html).
