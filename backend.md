# BACKEND.md - order-delivery-pks

## Módulos y Servicios
El backend está construido con **Spring Boot 3.2.0** y **Java 17**, estructurado en paquetes que siguen una lógica de separación de responsabilidades:

- `application.service`: Contiene la lógica de orquestación y procesamiento de entregas (`DeliveryService`).
- `infrastructure.kafka`: Adaptadores para consumo y producción de mensajes.
- `infrastructure.repository`: Implementaciones de persistencia (JPA).
- `shared.dto`: Objetos de transferencia de datos comunes.

## APIs (Integración)
El microservicio actúa principalmente como consumidor, pero interactúa con las siguientes APIs externas:
- **Order Fulfillment API**:
    - `confirm`: `/order-fullfilment/bridge/confirm`
    - `bridgeFulfillment`: `/order-fullfilment/bridge/bridgeFulfillment`
- **Inventory Inquiry API**:
    - `consultInventoryOO`: `/inventory-inquiry/api/consultInventoryOO`
    - `compareInventory`: `/inventory-inquiry/api/compareInventory`

## Eventos y Mensajería
Se utiliza **Kafka** como columna vertebral de la comunicación.

| Tópico | Dirección | Descripción |
| :--- | :--- | :--- |
| `order-delivery-pks-topic` | Entrada | Recepción de órdenes para procesamiento. |
| `order-status-update-topic` | Salida | Notificación de cambios de estado de la orden. |
| `order-error-topic` | Salida | Registro de errores técnicos o de negocio. |

## Datos y Persistencia
- **Oracle DB**: Base de datos principal para el almacenamiento de estados y logs de auditoría.
- **DB2 (AS400)**: Integración con sistemas legacy para validaciones específicas mediante `jt400`.

## Seguridad
- **Config Server Auth**: Autenticación básica para obtener configuraciones centralizadas.
- **Protocolos**: Uso de HTTPS para llamadas a APIs externas y SSL/TLS para conexiones a Kafka (dependiendo del ambiente).

## Observabilidad
- **Actuator**: `/actuator/health`, `/actuator/info`.
- **Métricas**: `/actuator/prometheus` para recolección de métricas de JVM, Kafka y HTTP.
- **Trazabilidad**: Uso de `ThreadContext` (Log4j2) para correlacionar logs por `requestId`.

## Diagrama de Componentes
```mermaid
component
    [Kafka Consumer] --> [Delivery Service]
    [Delivery Service] --> [Oracle JPA]
    [Delivery Service] --> [AS400 Client]
    [Delivery Service] --> [REST Clients]
    [Delivery Service] --> [Kafka Producers]
```
