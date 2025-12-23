# SYSTEM.md - order-delivery-pks

## Propósito
El componente `order-delivery-pks` es un microservicio crítico dentro del ecosistema de orquestación de órdenes. Su función principal es procesar las solicitudes de creación de entregas (delivery) en el sistema Oracle Order Orchestration (OO), actuando como un puente entre los eventos de mensajería y la lógica de negocio de orquestación.

## Alcance
- **Consumo de eventos**: Escucha mensajes del tópico de Kafka para nuevas entregas.
- **Validación y Transformación**: Procesa la información de la orden y la adapta al formato requerido por Oracle OO.
- **Integración con Oracle OO**: Invoca los servicios de orquestación para confirmar y procesar el cumplimiento de la orden (Order Fulfillment).
- **Notificación de Estado**: Publica actualizaciones de estado y errores en tópicos dedicados de Kafka.

## Arquitectura
El sistema sigue una arquitectura orientada a eventos (Event-Driven) con una estructura interna basada en principios de Arquitectura Hexagonal/Clean Architecture para separar la infraestructura de la lógica de negocio.

### Diagrama de Arquitectura de Alto Nivel
```mermaid
graph TD
    K_IN[Kafka: order-delivery-pks-topic] -->|Consuma| APP[order-delivery-pks]
    APP -->|Consulta/Persiste| DB_ORA[(Oracle DB)]
    APP -->|Legacy Sync| DB_AS400[(DB2 AS400)]
    APP -->|API REST| OO[Oracle Order Orchestration]
    APP -->|Publica| K_OUT[Kafka: order-status-update-topic]
    APP -->|Publica| K_ERR[Kafka: order-error-topic]
    APP -->|Discovery| EUREKA[Eureka Server]
    APP -->|Config| CONFIG[Config Server]
```

## Flujo End-to-End
1. **Entrada**: Un evento llega al tópico `order-delivery-pks-topic`.
2. **Procesamiento**:
    - `DeliveryConsumer` recibe el mensaje.
    - `DeliveryService` ejecuta la lógica de negocio.
    - Se consultan existencias o datos maestros en Oracle/AS400 si es necesario.
3. **Integración**: Se consumen las APIs de `Order Fulfillment` (confirmación y proceso).
4. **Salida**: 
    - En éxito: Se envía evento a `order-status-update-topic`.
    - En error: Se envía detalle a `order-error-topic`.

## Decisiones Clave
- **Java 17 & Spring Boot 3.2**: Uso de versiones modernas para aprovechar mejoras de rendimiento y seguridad.
- **Resiliencia**: Implementación de reintentos y manejo de errores centralizado para evitar pérdida de mensajes.
- **Observabilidad**: Exposición de métricas via Micrometer/Prometheus para monitoreo proactivo.

