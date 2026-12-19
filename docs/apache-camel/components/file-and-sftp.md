# Files and SFTP

The `file` component reads and writes files in a folder. `sftp` does the same on a remote server. This is the Camel equivalent of a webMethods file polling port.

## Reading files (consumer)

```yaml
- route:
    from:
      uri: file:inbox
      parameters:
        include: ".*\\.csv"
        move: done
        moveFailed: error
        delay: 5000
      steps:
        - log: "Processing ${header.CamelFileName}"
```

```java
from("file:inbox?include=.*\\.csv&move=done&moveFailed=error&delay=5000")
    .log("Processing ${header.CamelFileName}");
```

| Option | Meaning |
|---|---|
| `include` / `exclude` | Regex on the file name |
| `antInclude` | Ant-style pattern, e.g. `**/*.csv` |
| `move` | Move the file here **after success** (default folder is `.camel`) |
| `moveFailed` | Move the file here if processing **fails** |
| `delete=true` | Delete after success |
| `noop=true` | Leave the file; Camel remembers it by name to avoid repeats |
| `delay` | Poll interval in ms (default 500) |
| `initialDelay` | Wait before the first poll |
| `recursive=true` | Include sub-folders |
| `readLock` | How to avoid reading half-written files (`changed`, `fileLock`, ...) |
| `maxMessagesPerPoll` | Limit files per poll |

!!! warning "Default behaviour"
    With no options Camel moves processed files into a hidden `.camel` folder. Use `noop=true`, `move=` or `delete=true` explicitly so the behaviour is obvious.

!!! tip "Large or slow-writing files"
    If a producer writes files slowly, use `readLock=changed` so Camel waits until the file stops growing.

## Writing files (producer)

```java
.setHeader("CamelFileName", simple("order-${header.orderId}.json"))
.to("file:outbox")
```

```yaml
- setHeader:
    name: CamelFileName
    simple: "order-${header.orderId}.json"
- to: "file:outbox"
```

| Option | Meaning |
|---|---|
| `fileExist=Override` | Replace an existing file (default) |
| `fileExist=Append` | Append to it |
| `fileExist=Fail` | Throw an error |
| `fileExist=Ignore` | Skip silently |
| `tempFileName=${file:name}.tmp` | Write to a temp name, then rename (avoids partial files) |

## Processing a CSV file line by line

```java
from("file:inbox?include=.*\\.csv&move=done")
    .routeId("csv-import")
    .split(body().tokenize("\n")).streaming()
        .filter(simple("${body} != ''"))
        .log("Line: ${body}")
        .to("direct:save-line")
    .end();
```

`streaming()` reads a large file part by part instead of loading it all.

## SFTP

```java
from("sftp:{{sftp.host}}:22/outgoing"
        + "?username={{sftp.user}}"
        + "&password=RAW({{sftp.password}})"
        + "&delete=true&delay=30000")
    .to("file:inbox");
```

| Option | Meaning |
|---|---|
| `username`, `password` | Credentials. Wrap with `RAW(...)` so special characters are not parsed. |
| `privateKeyFile` | Use key authentication instead of a password |
| `knownHostsFile` | Verify the server's host key |
| `strictHostKeyChecking=yes` | Reject unknown servers (recommended) |
| `passiveMode=true` | For FTP behind firewalls |
| `delete`, `move`, `noop` | Same meaning as for `file` |

!!! warning "Never hard-code credentials"
    Keep passwords in environment variables or a secret store and reference them with `{{...}}` placeholders. See [Deployment](../deployment/index.md).

## Quick test

```bash
mkdir inbox
camel run csv.yaml --dev
printf "a,1\nb,2\n" > inbox/data.csv
```

Next: [HTTP and REST](http-and-rest.md).
