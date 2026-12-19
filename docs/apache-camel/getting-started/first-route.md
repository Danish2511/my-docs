# Your First Route

You will run a route that prints a message every second, then change it live.

## 1. Create a working folder

```bash
mkdir camel-lab
cd camel-lab
```

## 2. Generate and run a YAML route

```bash
camel init hello.yaml
camel run hello.yaml
```

You will see log lines similar to:

```text
Hello Camel from route-xxxx
Hello Camel from route-xxxx
```

Press **Ctrl+C** to stop.

## 3. Read the route

`camel init` creates a file like this (yours may differ slightly):

```yaml
- route:
    from:
      uri: timer:hello
      parameters:
        period: 1000
      steps:
        - setBody:
            simple: "Hello Camel from ${routeId}"
        - log: "${body}"
```

| Part | Meaning |
|---|---|
| `from: uri: timer:hello` | **Consumer.** The `timer` component fires an event... |
| `parameters: period: 1000` | ...every 1000 ms (1 second) |
| `setBody` | Put a text in the message body. `${routeId}` is a [Simple language](../core-concepts/simple-language.md) expression. |
| `log` | Write the body to the log |

```mermaid
flowchart LR
    A["timer:hello<br/>every 1s"] --> B["setBody<br/>Hello Camel"] --> C["log<br/>print body"]
```

## 4. Change it live (dev mode)

```bash
camel run hello.yaml --dev
```

Leave it running, edit `hello.yaml`, for example change the text to `Hello Danish from ${routeId}`, and **save**. Camel reloads the route automatically.

## 5. Try the same route in Java

```bash
camel init Hello.java
camel run Hello.java
```

The generated class is equivalent to:

```java
import org.apache.camel.builder.RouteBuilder;

public class Hello extends RouteBuilder {
    @Override
    public void configure() throws Exception {
        from("timer:java?period=1000")
            .setBody().simple("Hello Camel from ${routeId}")
            .log("${body}");
    }
}
```

The **file extension decides the language**: `.yaml`, `.java` or `.xml`.

## 6. Inspect a running route

Open a **second** terminal while a route runs:

```bash
camel ps          # running integrations
camel get route   # route status and counters
camel log         # follow the log
```

## 7. A route that does something useful

Create `files.yaml`. It watches a folder, logs each file and moves it away when done:

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        move: done
      steps:
        - log: "Received ${header.CamelFileName} (${header.CamelFileLength} bytes)"
```

```bash
mkdir inbox
camel run files.yaml --dev
```

In another terminal, drop a file in `inbox`:

```bash
echo "hello" > inbox/test.txt
```

Camel logs the file and moves it into `inbox/done`.

## What you learned

- A route = **from** (input) + **steps** + optional **to** (output).
- Endpoints are URIs: `timer:...`, `file:...`.
- The CLI runs YAML, Java and XML, and `--dev` reloads on save.

Next: [Core Concepts](../core-concepts/index.md).
