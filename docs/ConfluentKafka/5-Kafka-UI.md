# Kafka-UI Guide.md

## Introduction
Kafka-UI is a powerful tool that provides a web-based interface for managing and monitoring Kafka clusters. It simplifies tasks such as topic management, consumer group tracking, and real-time message inspection, making it ideal for developers and administrators.

---

## Features

1. **Topic Management**:
   - View, create, and delete topics.
   - Inspect topic configurations and partition details.

2. **Consumer Group Monitoring**:
   - Monitor offsets and lag for consumer groups.
   - Reset offsets interactively.

3. **Message Browsing**:
   - Produce and consume messages directly from the UI.
   - Filter messages based on key, offset, or timestamp.

4. **Cluster Monitoring**:
   - View broker details and metrics.
   - Identify partition replication issues.

---

## Installation

### Prerequisites
1. **Java 11 or higher** installed on your machine.
2. **Kafka Cluster** setup and running. Refer to [Setup.md](./3-Setup-WSL-Ubuntu.md) for details.

### Steps to Install
1. Download the Kafka-UI JAR file:
   ```bash
   curl -O https://example.com/kafka-ui.jar
   ```
   Replace the URL with the official Kafka-UI download link.

2. Create a `application-local.yml` configuration file for Kafka-UI:
   ```yaml
   server:
     port: 8080
   kafka:
     clusters:
       - name: local
         bootstrapServers: localhost:9092
   ```

3. Start Kafka-UI:
   ```bash
   java -Dspring.config.additional-location=application-local.yml \
        --add-opens java.rmi/javax.rmi.ssl=ALL-UNNAMED \
        -jar kafka-ui.jar
   ```

4. Access the interface in a browser at `http://localhost:8080`.

---

## Using Kafka-UI

### 1. Navigating the Dashboard
- **Clusters**: Displays an overview of connected Kafka clusters.
- **Topics**: Lists all topics with details like partitions, replication, and message counts.
- **Consumer Groups**: Shows all consumer groups and their lag.

### 2. Managing Topics
- **Create a New Topic**:
  1. Click on "Topics" > "Create New Topic".
  2. Specify the topic name, number of partitions, and replication factor.

- **Inspect a Topic**:
  1. Click on a topic name to view its details.
  2. Browse messages, partitions, and configuration settings.

### 3. Monitoring Consumer Groups
- View the lag for each consumer group to ensure they are consuming messages effectively.
- Reset consumer group offsets interactively via the UI.

### 4. Producing and Consuming Messages
- **Produce Messages**:
  1. Select a topic and navigate to the "Produce" tab.
  2. Enter the message key, value, and optional headers.

- **Consume Messages**:
  1. Navigate to the "Messages" tab of a topic.
  2. Browse messages by specifying an offset or timestamp.

---

## Configuration Options

| Parameter                  | Description                                      |
|----------------------------|--------------------------------------------------|
| `server.port`              | Port on which Kafka-UI will run.                |
| `kafka.clusters.name`      | Name of the Kafka cluster.                      |
| `kafka.clusters.bootstrapServers` | Bootstrap servers for the Kafka cluster.    |
| `kafka.clusters.schemaRegistry`   | URL of the schema registry for the cluster. |

Example `application-local.yml` with Schema Registry:
```yaml
server:
  port: 8080
kafka:
  clusters:
    - name: local
      bootstrapServers: localhost:9092
      schemaRegistry: http://localhost:8081
```

---

## Troubleshooting

| Issue                        | Solution                                         |
|------------------------------|-------------------------------------------------|
| Kafka-UI not starting        | Ensure `application-local.yml` is correctly configured. |
| Unable to connect to cluster | Verify `bootstrapServers` and Kafka cluster availability. |
| UI not accessible            | Confirm the port is not blocked or in use.      |

---

## Next Steps
- Refer to [KafkaCommands.md](./2-Commands.md) for CLI-based Kafka management.
- Check [SchemaRegistry.md](./4-Schema-Registry.md) to explore schema management.
