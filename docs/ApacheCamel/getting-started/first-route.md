# Create Your First Apache Camel Route

We will create a small route that logs a message every second.

## Option 1: YAML DSL

Create a working directory:

```powershell
mkdir camel-first-route
cd camel-first-route
```

Create a starter YAML route using Camel:

```powershell
camel init hello.yaml
```

Open `hello.yaml` and review the generated route. A simple YAML DSL route can look like this:

```yaml
- route:
    id: hello-camel
    from:
      uri: "timer:hello?period=1000"
      steps:
        - setBody:
            constant: "Hello from Apache Camel"
        - log: "${body}"
```

Run it:

```powershell
camel run hello.yaml
```

You should see the message printed repeatedly. Stop the application with `Ctrl+C`.

## Option 2: Java DSL

Create a Java route file:

```powershell
camel init Hello.java
```

A basic Java DSL route is:

```java
import org.apache.camel.builder.RouteBuilder;

public class Hello extends RouteBuilder {
    @Override
    public void configure() {
        from("timer:hello?period=1000")
            .setBody(constant("Hello from Apache Camel"))
            .log("${body}");
    }
}
```

Run it:

```powershell
camel run Hello.java
```

Stop it with `Ctrl+C`.

## Development mode

Camel CLI supports development mode with automatic route reload:

```powershell
camel run hello.yaml --dev
```

Edit and save the YAML file while the process is running to see the route reload.

## What did we learn?

- `from(...)` defines the route's input endpoint.
- `timer:hello` uses the Timer component.
- `period=1000` sets a one-second interval.
- `setBody(...)` changes the message body.
- `log(...)` writes message information to the application log.

The exact output and startup messages may vary by Camel release.

Official reference: [Camel CLI – Getting Started](https://camel.apache.org/manual/camel-jbang-getting-started.html).
