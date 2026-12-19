# Setup: Installing and Configuring Confluent Kafka on WSL Ubuntu

This guide walks you through setting up Confluent Kafka on a Windows Subsystem for Linux (WSL) Ubuntu environment.

---

## Prerequisites
Before starting, ensure the following are installed and configured:
1. **Windows with WSL**:
   - Install WSL and set up Ubuntu. Follow the [official WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install).
2. **Java**:
   - Kafka requires Java 8 or higher. Install it using:
     ```bash
     sudo apt update
     sudo apt install openjdk-11-jdk -y
     ```
   - Verify installation:
     ```bash
     java -version
     ```
3. **cURL**:
   - Required for downloading the Confluent Platform. Install it using:
     ```bash
     sudo apt install curl -y
     ```

---

## Installation Steps

### 1. Download Confluent Kafka
Download the Confluent Platform archive using cURL:
```bash
curl -O https://packages.confluent.io/archive/7.8/confluent-7.8.0.zip
```

### 2. Extract the Files
Extract the downloaded archive:
```bash
unzip confluent-7.8.0.zip
```
The extracted directories include:
| Directory   | Description                                 |
|-------------|---------------------------------------------|
| `/bin/`     | Scripts for starting/stopping services      |
| `/etc/`     | Configuration files                        |
| `/lib/`     | Systemd services                           |
| `/libexec/` | Multi-platform CLI binaries                |
| `/share/`   | Jars and licenses                          |
| `/src/`     | Source files requiring platform-dependent builds |

### 3. Set Up Environment Variables
Update environment variables for easy access:
1. Open `~/.bashrc` for editing:
   ```bash
   nano ~/.bashrc
   ```
2. Add the following lines:
   ```bash
   export CONFLUENT_HOME=~/confluent-7.8.0
   export PATH=$PATH:$CONFLUENT_HOME/bin
   ```
3. Save and reload the configuration:
   ```bash
   source ~/.bashrc
   ```

---

## Starting Services

### 1. Start ZooKeeper
ZooKeeper coordinates Kafka brokers. Start it using:
```bash
zookeeper-server-start $CONFLUENT_HOME/etc/kafka/zookeeper.properties
```

### 2. Start Kafka Broker
Run the Kafka broker to handle data streams:
```bash
kafka-server-start $CONFLUENT_HOME/etc/kafka/server.properties
```

### 3. Start Schema Registry
The Schema Registry manages Avro schemas. Start it with:
```bash
schema-registry-start $CONFLUENT_HOME/etc/schema-registry/schema-registry.properties
```

### 4. Start Kafka-UI
Kafka-UI provides a graphical interface to manage Kafka. Start it with:
```bash
java -Dspring.config.additional-location=application-local.yml --add-opens java.rmi/javax.rmi.ssl=ALL-UNNAMED -jar kafka-ui.jar
```

---

## Verifying the Setup
1. Access Kafka-UI in a browser at `http://localhost:<configured-port>`.
2. Ensure ZooKeeper, Kafka Broker, Schema Registry, and Kafka-UI services are running.
3. Test Kafka by creating topics, producing, and consuming messages.

---

## Troubleshooting

| Issue                        | Possible Solution                                    |
|------------------------------|-----------------------------------------------------|
| Ports already in use         | Use `netstat` to identify and terminate processes.  |
| ZooKeeper/Kafka fails to start | Check logs in the `logs` directory for errors.    |
| Kafka-UI not loading         | Verify `application-local.yml` configuration.       |

---

## Next Steps
- [SchemaRegistry.md](./4-Schema-Registry.md): Explore Schema Registry for managing schemas.
- [KafkaCommands.md](./2-Commands.md): Practice Kafka commands with examples.

## Troubleshooting

| Issue                          | Possible Solution                                       |
| ------------------------------ | ------------------------------------------------------- |
| Ports are already in use       | Use `netstat` to check and kill conflicting processes.  |
| ZooKeeper/Kafka fails to start | Check logs in the `logs` directory for errors.          |
| Kafka-UI not loading           | Ensure `application-local.yml` is correctly configured. |
