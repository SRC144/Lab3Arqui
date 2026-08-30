# E — Escalamiento del Sistema SendIt

## 1. Escalamiento de la Capa de Aplicación (Servidores)

La API de SendIt se diseña de forma **stateless** (sin estado en el servidor). Toda sesión o token JWT se valida de forma criptográfica, lo que permite un escalamiento horizontal (Scale Out) sin necesidad de compartir memoria entre servidores.

```mermaid
graph TD
    User(["Usuarios / Tiendas / Web"]) --> LB["Load Balancer"]
    subgraph app_cluster ["Cluster de Aplicación (Auto-scaling)"]
        LB --> App1["Instancia de App 1"]
        LB --> App2["Instancia de App 2"]
        LB --> App3["Instancia de App 3"]
        LB --> App4["Instancia de App N..."]
    end
Estrategia de Crecimiento:
De 400 RPS a +800 RPS: El incremento de carga se resuelve agregando instancias idénticas del backend detrás del balanceador de carga.
Métricas de Auto-scaling: Las instancias de aplicación se escalan automáticamente en la nube utilizando reglas basadas en:
Uso de CPU (> 70% por más de 3 minutos).
Concurrencia de solicitudes HTTP activas.
Balanceador de Carga: El Load Balancer distribuye el tráfico utilizando algoritmos tipo Round Robin o Least Connections, aislando cualquier instancia de servidor que falle.
2. Escalamiento de Base de Datos
La base de datos relacional (PostgreSQL) es el punto más sensible debido a la necesidad de consistencia ACID en transacciones financieras. Para evitar que las consultas lentas de lectura (ej. analistas de finanzas o cajeros buscando históricos) bloqueen los pagos y retiros, se implementa un patrón Primary-Replica.
graph TD
    App["Servidores de Aplicación"] -->|Escrituras / Transacciones| DB_Primary[("Base de Datos Principal (Primary)")]
    App -->|Consultas / Lecturas| DB_Replica1[("Réplica de Lectura 1")]
    App -->|Consultas / Lecturas| DB_Replica2[("Réplica de Lectura 2")]
    DB_Primary -.->|Replicación Asíncrona| DB_Replica1
    DB_Primary -.->|Replicación Asíncrona| DB_Replica2
Reglas de Acceso a Datos:
Operaciones Críticas en Primary: Todas las inserciones y mutaciones de estado de remesas (CREATED -> PAID -> AVAILABLE -> PICKED_UP) se realizan directamente en la Base de Datos Principal (Primary DB). Esto garantiza consistencia fuerte e impide condiciones de carrera (evita que un beneficiario intente cobrar una remesa de forma simultánea en dos tiendas).
Lecturas en Réplicas (Read Replicas): Las consultas de estados de envío, listados de tiendas activas, catálogos de países y descargas de reportes para Finanzas se redirigen a las réplicas de lectura.
Replicación: Para mantener el rendimiento de escritura de la base de datos principal, la replicación hacia las instancias de lectura se ejecuta de forma asíncrona, manteniendo un desfase inferior a 100ms.
3. Procesamiento Asíncrono (Message Queue)
Para que el backend responda en menos de 200ms, liberamos al hilo de ejecución principal de cualquier tarea que no requiera consistencia inmediata de base de datos. Procesos como el envío de correos, alertas de WhatsApp y notificaciones push se procesan de forma asíncrona.
graph LR
    API["API Backend (SendIt)"] -->|Publicar Evento| MQ["Message Queue (RabbitMQ)"]
    subgraph workers_pool ["Pool de Workers (Procesamiento Asíncrono)"]
        MQ --> Worker1["Worker de Notificación 1"]
        MQ --> Worker2["Worker de Notificación 2"]
    end
    Worker1 -->|WhatsApp/Email| Provider(["Proveedores Externos (Terceros)"])
    Worker2 -->|WhatsApp/Email| Provider
Beneficios del Desacoplamiento:
Tolerancia a fallos: Si el servicio de WhatsApp de terceros se cae, la transacción financiera de la remesa se completa sin errores. Las notificaciones quedan en cola (Message Queue) para reintentarse automáticamente cuando el proveedor se recupere.
Rendimiento: Evitamos latencias adicionales en las solicitudes del cliente móvil, mejorando drásticamente la experiencia de usuario.
4. Escalamiento del Almacenamiento
De acuerdo con nuestras estimaciones, el almacenamiento a 7 años alcanzará un tamaño lógico aproximado de 8 TB (con réplicas y backups subirá a 20-25 TB físicos). Segmentamos físicamente los datos para evitar que el crecimiento de archivos degrade el rendimiento general.
graph TD
    App["Servidores de Aplicación"] -->|SQL / Transacciones| Postgres[("PostgreSQL (Transaccional)")]
    App -->|PDF / Imágenes KYC| S3["Amazon S3 (Object Storage)"]
    App -->|Logs de Auditoría| AuditDB[("Elasticsearch (Históricos / Logs)")]
Datos Transaccionales: Guardados en PostgreSQL. Se aplican políticas de particionamiento de tablas por año para mantener los índices de remesas activas optimizados.
Documentos KYC (Object Storage): Almacenados en Amazon S3. La base de datos SQL solo contiene URLs. Esto permite un crecimiento ilimitado y económico de almacenamiento de archivos sin impactar el motor relacional.
Auditoría y Logs históricos: Se mueven hacia almacenamiento frío o motores optimizados para la indexación de textos (ej. Elasticsearch) una vez transcurrido el cierre de mes, aliviando la carga de PostgreSQL.