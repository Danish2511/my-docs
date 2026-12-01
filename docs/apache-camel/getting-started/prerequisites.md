# Prerequisites

The quickest current Camel CLI installation path requires **Java 21 or later**. The CLI downloads required dependencies on first use, so internet access is needed.

## Check Java

In PowerShell:

```powershell
java -version
```

You should see Java 21 or a later version.

If Java is not installed, install a supported JDK distribution and configure `JAVA_HOME` and `PATH`, then open a new terminal.

## Check the command line

```powershell
java -version
git --version
```

JBang is optional if you use the official Windows installer script. If you already use JBang, you can install Camel CLI through it.

## Recommended tools

- JDK 21+
- PowerShell
- VS Code or another Java-capable editor
- Internet connection for initial dependency downloads

## Note

The Camel CLI is ideal for learning and prototyping. For a production application, choose a runtime and packaging approach appropriate to your project, such as Camel Main, Spring Boot, or Quarkus.
