# OPS.md - order-delivery-pks

## Build y Deploy
El proyecto utiliza **Maven** para la gestión de dependencias y construcción del artefacto.

- **Comando de compilación**: `mvn clean install`
- **Artefacto**: `delivery-pks-1.0.0.jar` (ubicado en `target/`)

## Docker
El servicio está empaquetado como una imagen Docker para facilitar su despliegue y portabilidad.

### Dockerfile (Resumen)
```dockerfile
# Se utiliza una imagen base de OpenJDK 17
FROM openjdk:17-jdk-slim
COPY target/delivery-pks-*.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

## CI/CD
Se utiliza un **Jenkinsfile** para automatizar el ciclo de vida de entrega:
1. **Checkout**: Obtención del código fuente.
2. **Build**: Compilación y pruebas unitarias.
3. **Análisis**: Integración con SonarQube para calidad de código.
4. **Push**: Envío de la imagen al registro de contenedores.
5. **Deploy**: Actualización en el ambiente correspondiente.

## Variables de Entorno (Clave)
| Variable | Descripción |
| :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | Perfil activo (dev, qa, prod). |
| `SPRING_CONFIG_URI` | URL del Config Server. |
| `SPRING_KAFKA_BOOTSTRAP_SERVERS` | Direcciones de los brokers de Kafka. |

## Monitoreo y Alertas
- **Prometheus**: Recolecta métricas del endpoint `/actuator/prometheus`.
- **Grafana**: Dashboard para visualización de throughput de Kafka, latencia de APIs y estado de la JVM.
- **Alertas**:
    - Kafka Lag > Umbral definido.
    - Error rate (tópico `order-error-topic`) > 5% en 5 min.
    - Heap Memory Usage > 85%.

## Runbooks
### Alta Latencia en Kafka (Lag)
1. Verificar conectividad con los brokers.
2. Escalar el número de consumidores (incrementar `concurrency` en `@KafkaListener` si las particiones lo permiten).
3. Revisar logs en busca de errores de deserialización o bloqueos en llamadas a DB/APIs externas.

## Diagrama de Despliegue
```mermaid
graph LR
    SUB[GitHub/Bitbucket] -->|Webhook| JEN[Jenkins]
    JEN -->|Build & Push| REG[Docker Registry]
    REG -->|Pull| DOCKER[Docker Host / K8s]
    DOCKER -->|Metrics| PROM[Prometheus]
    PROM --> GRA[Grafana]
```
