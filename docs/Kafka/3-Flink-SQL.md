# Processing Kafka Events with Flink SQL

### ✅ **Goal**

Process Kafka events using Flink SQL and filter transactions where `amount > 1000`.

---

### 🔹 **Step-by-Step Guide**

---

#### **1. Paste sample JSON records into a file**

Create a file `transactions.json` with the following content:

```json
{"id": 1, "amount": 500, "type": "purchase"}
{"id": 2, "amount": 1500, "type": "withdraw"}
{"id": 3, "amount": 800, "type": "deposit"}
```

---

#### **2. Create Kafka topic**

```bash
docker exec -it broker kafka-topics --create \
  --topic input_topic \
  --bootstrap-server broker:29092 \
  --partitions 1 --replication-factor 1
```

---

#### **3. Produce sample events to Kafka**

```bash
docker exec -i broker kafka-console-producer \
  --broker-list broker:29092 \
  --topic input_topic <<EOF
{"id": 1, "amount": 500, "type": "purchase"}
{"id": 2, "amount": 1500, "type": "withdraw"}
{"id": 3, "amount": 800, "type": "deposit"}
EOF
```

---

#### **4. Access the Flink SQL CLI**

```bash
docker exec -it flink-sql-client ./bin/sql-client.sh
```

---

#### **5. Define the Kafka source table in Flink SQL**

```sql
CREATE TABLE transactions (
  id INT,
  amount DOUBLE,
  type STRING
) WITH (
  'connector' = 'kafka',
  'topic' = 'input_topic',
  'properties.bootstrap.servers' = 'broker:29092',
  'scan.startup.mode' = 'earliest-offset',
  'format' = 'json'
);
```

---

#### **6. Query the data**

```sql
SELECT * FROM transactions WHERE amount > 1000;
```

✅ This will output:

```
+----+--------+-----------+
| id | amount |   type    |
+----+--------+-----------+
|  2 | 1500.0 | withdraw  |
+----+--------+-----------+
```

---

#### **7. (Optional) Create a Kafka sink table**

```sql
CREATE TABLE high_value_txns (
  id INT,
  amount DOUBLE,
  type STRING
) WITH (
  'connector' = 'kafka',
  'topic' = 'high_value_topic',
  'properties.bootstrap.servers' = 'broker:29092',
  'format' = 'json'
);
```

---

#### **8. Insert into sink from source**

```sql
INSERT INTO high_value_txns
SELECT * FROM transactions WHERE amount > 1000;
```

---

This sets up a real-time data pipeline using **Kafka + Flink SQL**, and helps you understand how Flink continuously processes streaming data.
