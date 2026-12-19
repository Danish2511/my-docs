# Troubleshooting

## Setup and CLI

| Symptom | Cause | Fix |
|---|---|---|
| `camel` is not recognised | PATH not refreshed | Close and reopen the terminal |
| Java version error | JDK older than 21 | Install Java 21+ and check `java -version` |
| Dependencies will not download | Corporate proxy or blocked Maven Central | Ask for the approved proxy or mirror; configure Maven `settings.xml` and the JVM proxy options |
| First run very slow | One-time dependency download | Wait; later runs are fast |
| Port 8080 already in use | Another app on that port | `camel run x.yaml --port=8081` or stop the other app; in Spring Boot set `server.port` |
| Route file not picked up | Wrong extension or location | Use `.yaml`, `.java` or `.xml` in the folder you run from |

## Routes and runtime

| Symptom or error | Cause | Fix |
|---|---|---|
| `No component found with scheme: xyz` | Component library missing | CLI: usually automatic, retry. Maven: add `camel-xyz-starter` |
| `FailedToCreateRouteException` | Typo in a URI, option or expression | Read the "caused by" line: it names the bad option |
| `NoTypeConversionAvailableException` | Camel cannot convert the body | Add `camel-jackson`, or use `convertBodyTo(String.class)`, or check the body type |
| `DirectConsumerNotAvailableException` | `to("direct:x")` has no `from("direct:x")` | Create it, or fix the name. Names must match exactly |
| Body is empty the second time you read it | It was a **stream** (HTTP, large file) and was already consumed | `.convertBodyTo(String.class)` early, or enable stream caching |
| `${header.x}` is empty | Header name is wrong or case differs, or a previous step replaced headers | Log `${headers}` to see them all |
| `${body.field}` fails | Body is still JSON text, not an object | `unmarshal` to a class first |
| Simple comparison is false when it should be true | Comparing text with a number | Use `bodyAs(Integer)` or convert first |
| A header you did not set is sent to another system | Headers travel with the message | `removeHeaders("*")` before calling out |
| The route never starts | Consumer failed to start, or no `run-controller` in a non-web app | Check startup log; set `camel.main.run-controller=true` |
| `Cannot find a valid DataSource` | `dataSource=#name` does not match a bean | Check the bean name and `spring.datasource.*` |

## Files

| Symptom | Fix |
|---|---|
| Files are not picked up again | Camel remembers processed files (`noop=true` keeps a record, or they were moved to `.camel`). Use `move`, `delete=true` or `idempotent=false` deliberately |
| Half-written files are read | Add `readLock=changed` |
| Files appear in a hidden `.camel` folder | Default `move`. Set `move=` or `noop` explicitly |
| Path works on Windows but not in a container | Use forward slashes and a mounted volume path |

## Kafka

| Symptom | Fix |
|---|---|
| `Connection refused`, `Bootstrap broker disconnected` | Check `brokers` and that the broker's **advertised listeners** are reachable from where Camel runs |
| Consumer gets nothing | Group already has committed offsets: use a **new `groupId`** with `autoOffsetReset=earliest` |
| Consumer group id changes at every start | Set `groupId` explicitly |
| Messages skipped after a failure | Auto commit moved on. Use `breakOnFirstError=true` or manual commit |
| Out-of-order processing | Use a consistent `kafka.KEY`; one consumer per partition |
| Authentication errors | Check `securityProtocol`, `saslMechanism`, `saslJaasConfig` and the truststore |

## Spring Boot

| Symptom | Fix |
|---|---|
| Routes are not started | The `RouteBuilder` must be a Spring bean: add `@Component` |
| App exits immediately | No web server: set `camel.main.run-controller=true` |
| Dependency conflicts or `NoSuchMethodError` | Camel and Spring Boot versions mismatch. Use the pair from `camel export` |
| Property is ignored | Check spelling: Spring uses `kebab-case` (`sasl-jaas-config`) |

## Debugging tips

1. **Give every route an id** and read the id in the logs.
2. **Log what you have:** `.log("headers=${headers} body=${body}")` at the failing step (remove it afterwards).
3. **Shrink the route** until it works, then add steps back.
4. In the CLI: `camel run --dev`, `camel get route`, `camel log`, `camel trace`.
5. Search the exact error text on the component's page at [camel.apache.org/components](https://camel.apache.org/components/).

## Behind a corporate proxy

Maven settings (`~/.m2/settings.xml`):

```xml
<settings>
  <proxies>
    <proxy>
      <id>corp</id><active>true</active><protocol>https</protocol>
      <host>proxy.company.com</host><port>8080</port>
    </proxy>
  </proxies>
</settings>
```

JVM options for the CLI and apps (replace the host and port):

```powershell
$env:JAVA_TOOL_OPTIONS = "-Dhttps.proxyHost=proxy.company.com -Dhttps.proxyPort=8080"
```

If your company hosts an internal Maven mirror (Nexus, Artifactory), configure it as a `mirror` in `settings.xml` instead.
