# Install the Apache Camel CLI on Windows

The official Camel CLI installer for Windows PowerShell is:

```powershell
irm https://camel.apache.org/install.ps1 | iex
```

Open a new terminal if necessary, then verify the installation:

```powershell
camel version
```

Check your environment:

```powershell
camel doctor
```

The `doctor` command checks the Camel and Java environment, Maven repository connectivity, and optional tooling.

## Alternative: install using JBang

If JBang is already installed:

```powershell
jbang app install camel@apache/camel
```

Then verify:

```powershell
camel version
```

## Version selection

The installer defaults to the latest release. For a controlled environment, consult the official installation guide and pin an appropriate release line or exact version.

Official reference: [Camel CLI – Getting Started](https://camel.apache.org/manual/camel-jbang-getting-started.html).

> **Security note:** Before running an installer script, review the official source and your organization's software installation policies.
