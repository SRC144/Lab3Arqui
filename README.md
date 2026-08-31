# Lab3Arqui

### R — Requerimientos (Requirements)
Esta fase define qué problemas resuelve SendIt, para quién se construye y cuáles son las limitaciones regulatorias y operativas del negocio.
*   **Problema central:** Permitir envíos de dinero nacionales e internacionales en Latinoamérica con consistencia total, trazabilidad inalterable y mecanismos contra la duplicidad de transacciones.
*   **Perfiles del sistema:** Se aíslan las responsabilidades de 5 actores clave: *Remitente* (crea remesas), *Beneficiario* (retira efectivo), *Cajero* (procesa transacciones físicas), *Supervisor* (gestiona alertas y excepciones) y *Finanzas* (audita balances y conciliaciones).
*   **Entregable clave:** Un Backlog priorizado de requerimientos funcionales (como la integración con Currencycloud para cotización y recargos por recurrencia) y no funcionales (como consistencia ACID fuerte y aislamiento de canales).

### E — Estimar (Estimation)
Cálculos matemáticos detallados basados en un volumen real de crecimiento regional para justificar cuantitativamente la infraestructura del sistema.
*   **Volumen de negocio:** Proyección de **2 millones de usuarios registrados**, **180,000 usuarios activos diarios (DAU)**, **40,000 remesas creadas por día** y **30,000 retiros diarios**.
*   **RPS y Carga:** El sistema promedia un tráfico de 64 RPS, con un **pico diseñado de 400 RPS** (factor de pico de 5x más margen de holgura).
*   **Servidores:** Se justifica la necesidad de **4 servidores de aplicación** activos bajo configuración balanceada para garantizar tolerancia a fallos ($N+1$).
*   **Almacenamiento (7 años):** Alrededor de **8 TB lógicos** (3.6 TB de datos SQL transaccionales + 3 TB de archivos de identidad KYC + 1.4 TB de logs y metadatos), lo que equivale a **20-25 TB de almacenamiento físico** con réplicas y copias de seguridad.
*   **Ancho de Banda:** Capacidad de entrada en pico de **2 MB/s** y de salida de **5 MB/s**.

### D — Diseñar el Servicio (Service Design)
Establece las decisiones estructurales del software y cómo interactúan las interfaces de usuario con el núcleo del negocio de manera segura y sin acoplamiento.
*   **Patrón Arquitectónico:** Arquitectura **3-Tier (Tres Capas)** en un enfoque de **Monolito Modular**. Esto reduce drásticamente la complejidad operativa inicial de los microservicios, pero aísla los módulos de código (remesas, seguridad, pagos) para permitir una separación física de bases de datos o servicios en el futuro.
*   **Estrategia de Persistencia:** PostgreSQL actúa como fuente principal de verdad para transacciones ACID. Amazon S3 almacena de forma aislada los documentos de identidad KYC para no degradar el motor relacional. Redis en memoria almacena en caché las tasas de cambio FX de Currencycloud y configuraciones de países.
*   **Diseño de la API REST:** Un catálogo estructurado de endpoints seguros y *stateless*. Introduce el uso obligatorio del header **`X-Idempotency-Key`** en endpoints mutacionales para bloquear cualquier intento de doble cobro originado por reintentos de red.

### A — Armar el Modelo de Datos (Data Modeling)
Estructuración de las entidades de la base de datos para garantizar consistencia fuerte, auditoría inalterable y la correcta representación del ciclo de vida financiero de las órdenes de dinero.
*   **Esquema de Base de Datos:** Definición del diccionario de datos lógico compuesto por 9 entidades principales interconectadas (Users, KYC, Beneficiaries, Remittances, Payments, Pickups, Stores, FinancialTransactions, Audit).
*   **Tipos de Datos Críticos:** Uso obligatorio de llaves primarias `UUID` v4 y tipo `DECIMAL(18, 4)` en montos financieros para erradicar cualquier error de redondeo acumulativo.
*   **Ciclo de Vida de la Remesa:** Flujo de transiciones restringido a nivel lógico y transaccional:
    `CREATED` ──► `PENDING_PAYMENT` ──► `PAID` ──► `AVAILABLE` ──► `PICKED_UP` (estado terminal inmutable).

### L — Listar los Componentes (Component Listing)
Catálogo técnico de los bloques lógicos e infraestructura física que sustentan el ecosistema de SendIt y que complementan los diagramas de arquitectura del sistema.
*   **Diagramas de referencia:** Vinculación directa con los esquemas de producción cargados en la carpeta del repositorio (`DA_1.png` para flujos generales de datos y `DA_2.png` para el interior del monolito modular).
*   **Componentes mapeados:** Definición de roles del Balanceador de Carga, API Gateway de frontera, clúster de servidores de aplicación, colas de mensajería (Message Queue) para desacoplamiento asíncrono y los módulos de lógica de negocio (Idempotencia, Cambio de Moneda FX, Auditoría, Supervisor de Excepciones y Libro Mayor Contable).

### E — Escalar (System Scaling)
Planificación proactiva para responder ante cuellos de botella específicos y asegurar el crecimiento internacional de SendIt sin necesidad de reescribir la arquitectura de software.
*   **Capa de Aplicación:** Escalamiento horizontal (*Scale Out*) de servidores de aplicación basado en métricas de uso de CPU y solicitudes HTTP concurrentes.
*   **Capa de Datos:** Implementación del patrón de base de datos *Primary-Replica* (PostgreSQL). Las escrituras de dinero real van directo al Primary para garantizar consistencia, mientras que las lecturas y reportes pesados de finanzas se delegan a las réplicas de lectura.
*   **Procesamiento Asíncrono:** Desacoplamiento de tareas lentas (notificaciones por WhatsApp, correos, alertas push) enviándolas como eventos a un Message Queue (RabbitMQ) atendido por un pool de workers independientes.
*   **Internacionalización:** Diseño **Configuration-Driven** (guiado por datos). Las reglas fiscales, límites transaccionales, monedas de origen/destino y tarifas se definen en configuraciones dinámicas de base de datos cacheables en Redis, permitiendo abrir operaciones en un nuevo país inyectando parámetros en lugar de modificando código.
