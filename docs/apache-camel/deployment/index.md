# Docker and Kubernetes (AKS)

Package the Spring Boot service from the [project chapter](../projects/order-integration-end-to-end.md) as a container and run it on Kubernetes.

```mermaid
flowchart LR
    A[mvn package] --> B[Docker image] --> C["Azure Container Registry"] --> D["AKS<br/>Deployment + Service"]
    S[(Secret)] --> D
    CM[(ConfigMap)] --> D
```

## 1. Build the jar

```bash
mvn clean package
```

## 2. Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/order-service-1.0.0.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```bash
docker build -t order-service:1.0.0 .
docker run --rm -p 8080:8080 -e KAFKA_BROKERS=host.docker.internal:9092 order-service:1.0.0
```

!!! tip "Smaller images"
    A multi-stage build or Spring Boot layered jars keep images small and rebuilds fast. Build tools such as Jib (`mvn jib:build`) create images without a Dockerfile.

## 3. Configuration through environment variables

Spring maps environment variables onto properties, so the same image runs everywhere.

| Environment variable | Property |
|---|---|
| `KAFKA_BROKERS` | Used in `${KAFKA_BROKERS:localhost:9092}` |
| `CAMEL_COMPONENT_KAFKA_SECURITY_PROTOCOL` | `camel.component.kafka.security-protocol` |
| `SPRING_PROFILES_ACTIVE` | Active profile |
| `SERVER_PORT` | `server.port` |

## 4. Push to Azure Container Registry

```bash
az acr build --registry <acrName> --image order-service:1.0.0 .
az aks update --name <aksName> --resource-group <rg> --attach-acr <acrName>
```

`az acr build` builds in the cloud, so you do not need Docker locally. `--attach-acr` lets the cluster pull from the registry.

## 5. Kubernetes manifests

`k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: <acrName>.azurecr.io/order-service:1.0.0
          ports:
            - containerPort: 8080
          env:
            - name: KAFKA_BROKERS
              valueFrom:
                configMapKeyRef:
                  name: order-service-config
                  key: kafka-brokers
            - name: CAMEL_COMPONENT_KAFKA_SASL_JAAS_CONFIG
              valueFrom:
                secretKeyRef:
                  name: order-service-secrets
                  key: kafka-jaas-config
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              memory: 768Mi
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 20
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 40
```

`k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order-service
  ports:
    - port: 80
      targetPort: 8080
```

`k8s/config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-service-config
data:
  kafka-brokers: "kafka-0.kafka:9092"
```

Create the secret from the command line so it never enters git:

```bash
kubectl create secret generic order-service-secrets \
  --from-literal=kafka-jaas-config='org.apache.kafka.common.security.plain.PlainLoginModule required username="app" password="***";'
```

Deploy and check:

```bash
kubectl apply -f k8s/
kubectl get pods
kubectl logs deploy/order-service
kubectl port-forward svc/order-service 8080:80
```

The probes use Spring Boot Actuator; see [Monitoring](monitoring.md) for the dependency and properties.

## Skip the manifests: the Camel Kubernetes plugin

For quick deployments from a prototype, the Camel CLI can export and deploy for you:

```bash
camel plugin add kubernetes
camel kubernetes run orders.yaml --runtime=spring-boot --name=order-service
```

It exports a Spring Boot project, builds an image (Jib by default, no Docker daemon needed) and deploys it. Use `--image-registry` and `--image-group` for your registry, and `camel kubernetes logs --name=order-service` / `camel kubernetes delete --name=order-service` to inspect or remove it. For production pipelines, prefer committed manifests and CI/CD. Reference: [Camel JBang Kubernetes](https://camel.apache.org/manual/camel-jbang-kubernetes.html).

## Production checklist

- [ ] Image pinned to a version, not `latest`
- [ ] Secrets in Kubernetes Secrets or Azure Key Vault, never in the image
- [ ] CPU/memory requests and limits set
- [ ] Readiness and liveness probes configured
- [ ] **Two or more replicas**: but for Kafka consumers, the same `groupId` shares partitions; replicas beyond the partition count sit idle
- [ ] Dead-letter destination monitored
- [ ] Logs collected centrally (Azure Monitor, ELK)
- [ ] Graceful shutdown: Camel finishes in-flight messages when Kubernetes stops the pod

Next: [Monitoring](monitoring.md).
