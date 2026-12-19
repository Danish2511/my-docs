# Install the Camel CLI

The **Camel CLI** (built on JBang) runs routes from a single file with no project setup. It is ideal for learning and prototyping.

!!! warning "Development only"
    The CLI has no security or user permissions and is **not for production**. For production, [export to Spring Boot](../projects/spring-boot-project.md).

## Option A: official installer (recommended)

=== "Windows (PowerShell)"

    ```powershell
    irm https://camel.apache.org/install.ps1 | iex
    ```

=== "Linux / macOS"

    ```bash
    curl -fsSL https://camel.apache.org/install.sh | sh
    ```

By default this installs the **latest** release. To stay on the LTS line, add `--version LTS` on Linux/macOS (Windows uses a `-Version` parameter; see the [install page](https://camel.apache.org/manual/camel-jbang-getting-started.html)).

Close and reopen your terminal, then verify:

```bash
camel version
```

## Option B: with JBang

If you already use [JBang](https://www.jbang.dev/):

```bash
jbang app install camel@apache/camel
camel version
```

## Update later

```bash
camel self-update
```

## Everyday commands

| Command | What it does |
|---|---|
| `camel init hello.yaml` | Create a sample route file |
| `camel run hello.yaml` | Run it |
| `camel run hello.yaml --dev` | Run with **live reload** on save |
| `camel run *` | Run every route file in the folder |
| `camel ps` | List running integrations |
| `camel get route` | Show route status and statistics |
| `camel log` | Follow the logs of a running integration |
| `camel stop` | Stop a running integration |
| `camel export` | Generate a Maven project (Spring Boot, Quarkus, Camel Main) |

Press **Ctrl+C** to stop a route running in the foreground.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `camel` is not recognised | Open a **new** terminal so the updated PATH loads. |
| Complains about the Java version | Install Java 21+, then confirm with `java -version`. |
| First run is slow | It downloads dependencies once, then caches them. |
| Download errors behind a proxy | See [Troubleshooting](../reference/troubleshooting.md). |

Next: [Your first route](first-route.md).
