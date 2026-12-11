# SchemaRegistry.md

## Introduction to Schema Registry
The Schema Registry is a critical component of the Confluent Kafka ecosystem. It provides a centralized repository for managing Avro, JSON Schema, and Protobuf schemas used by Kafka topics, ensuring data compatibility and enforcing schema evolution.

---

## Why Use Schema Registry?

1. **Centralized Schema Management**:
   - Store and retrieve schemas in a consistent manner.
   - Prevent schema duplication and conflicts.

2. **Schema Validation**:
   - Enforce schema rules when producing and consuming messages.
   - Ensure data quality and compatibility.

3. **Schema Evolution**:
   - Allow changes to schemas (e.g., adding or removing fields) while maintaining compatibility.

4. **Supported Formats**:
   - Avro
   - JSON Schema
   - Protobuf

---

## Setting Up Schema Registry

### Prerequisites
- A running Kafka broker and ZooKeeper instance.
- Confluent Platform installed and configured (refer to [Setup.md](./3-Setup-WSL-Ubuntu.md)).

### Start Schema Registry Service
Start the Schema Registry server with the following command:
```bash
schema-registry-start $CONFLUENT_HOME/etc/schema-registry/schema-registry.properties
```

Verify that the Schema Registry service is running by checking the logs or accessing the REST API:
```bash
curl http://localhost:8081/subjects
```
The above command should return an empty array `[]` if no schemas are registered yet.

---

## Working with Schema Registry

### 1. Registering a Schema
To register a schema, use the REST API:
```bash
curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
--data '{"schema": "{\"type\":\"record\",\"name\":\"User\",\"fields\":[{\"name\":\"id\",\"type\":\"int\"},{\"name\":\"name\",\"type\":\"string\"}]}"' \
http://localhost:8081/subjects/<topic-name>-value/versions
```

#### Example:
```bash
curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
--data '{"schema": "{\"type\":\"record\",\"name\":\"Employee\",\"fields\":[{\"name\":\"empId\",\"type\":\"int\"},{\"name\":\"empName\",\"type\":\"string\"}]}"' \
http://localhost:8081/subjects/employee-topic-value/versions
```

### 2. Viewing Registered Schemas
List all schemas associated with a topic:
```bash
curl http://localhost:8081/subjects/<topic-name>-value/versions
```

Retrieve the details of a specific schema version:
```bash
curl http://localhost:8081/subjects/<topic-name>-value/versions/<version-number>
```

### 3. Testing Compatibility
Check schema compatibility before making changes:
```bash
curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
--data '{"schema": "{\"type\":\"record\",\"name\":\"User\",\"fields\":[{\"name\":\"id\",\"type\":\"int\"},{\"name\":\"email\",\"type\":\"string\"}]}"' \
http://localhost:8081/compatibility/subjects/<topic-name>-value/versions/<version-number>
```

### 4. Deleting a Schema
To delete all versions of a schema:
```bash
curl -X DELETE http://localhost:8081/subjects/<topic-name>-value
```

---

## Troubleshooting

| Issue                        | Possible Solution                                    |
|------------------------------|-----------------------------------------------------|
| Schema not registering       | Verify service logs and REST API endpoints.         |
| Compatibility errors         | Ensure schema evolution rules are followed.         |
| REST API not accessible      | Confirm the service is running on the correct port. |

---

## Next Steps
- Explore [KafkaCommands.md](./2-Commands.md) for practical commands.
- Learn about creating and managing Kafka topics with schemas.
