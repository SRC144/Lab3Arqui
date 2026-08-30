# D — Diseño del Servicio SendIt

Este documento define la estructura lógica, la estrategia de persistencia y el diseño de la API para el sistema de remesas **SendIt**. El objetivo es establecer un diseño desacoplado que facilite el desarrollo, garantice la consistencia del dinero real y soporte la concurrencia definida en las estimaciones.

---

## 1. Patrón de Arquitectura: Monolito Modular de 3 Capas (3-Tier)

Para SendIt implementamos un patrón **3-Tier** estructurado bajo un enfoque de **Monolito Modular**. 

### Capas del Sistema

┌────────────────────────────────────────────────────────┐ │                      PRESENTACIÓN                      │ │   (App Móvil [React Native] / Web App / App Tiendas)   │ └───────────────────────────┬────────────────────────────┘ │ (HTTPS / REST) ▼ ┌────────────────────────────────────────────────────────┐ │                        NEGOCIO                         │ │     (Backend API única - Lógica de Remesas/KYC)        │ └───────────────────────────┬────────────────────────────┘ │ (SQL / Driver / TCP) ▼ ┌────────────────────────────────────────────────────────┐ │                         DATOS                          │ │     (PostgreSQL Transaccional / S3 / Cache Redis)      │ └────────────────────────────────────────────────────────┘

*   **Capa de Presentación (Frontend):** Clientes desacoplados para los distintos perfiles de usuario. La aplicación móvil y web para remitentes/beneficiarios, la aplicación de escritorio para cajeros/supervisores en tiendas físicas, y el portal administrativo para el equipo de finanzas.
*   **Capa de Aplicación/Negocio (Backend):** Contiene la lógica del sistema (creación de remesas, flujos KYC, cálculo de comisiones, conciliaciones). Se organiza internamente de forma **modular**. Cada dominio (Usuarios, Remesas, Pagos, Notificaciones) está aislado en su propio módulo de código con límites claros, evitando el acoplamiento cruzado de base de datos.
*   **Capa de Datos (Persistencia):** Almacenamiento centralizado pero segregado físicamente según el tipo y uso de los datos.

### ¿Por qué Monolito Modular en lugar de Microservicios?
1.  **Complejidad Operativa Reducida:** Con un equipo de ingeniería inicial pequeño y un volumen de carga estimado en pico de **400 RPS**, montar microservicios generaría un sobrecosto de infraestructura, latencia de red y problemas de consistencia eventual difíciles de manejar para transacciones financieras.
2.  **Consistencia de Datos:** Un monolito permite manejar transacciones ACID locales en la base de datos relacional para operaciones críticas como el pago y retiro de dinero, evitando problemas de transacciones distribuidas (Sagas, compensaciones).
3.  **Facilidad de Migración:** Al estructurar el código en módulos independientes desde el día uno, si en el futuro el módulo de remesas o el de notificaciones necesita escalar de forma independiente, se podrá extraer a un microservicio sin reescribir todo el backend.

---

## 2. Estrategia de Persistencia de Datos

Para garantizar consistencia absoluta y alto rendimiento bajo los picos de carga calculados, dividimos la persistencia en tres tipos de almacenamiento:

### A. Base de Datos Relacional (SQL)
*   **Tecnología seleccionada:** PostgreSQL.
*   **Casos de uso:** Datos estructurados transaccionales (Usuarios, Beneficiarios, Remesas, Pagos, Retiros, Auditoría, Movimientos Financieros).
*   **Justificación:** El core del negocio es financiero. Necesitamos soporte nativo de transacciones ACID, claves foráneas para integridad referencial, bloqueos de filas para evitar condiciones de carrera (por ejemplo, que dos cajeros cobren la misma remesa en milisegundos de diferencia), y un lenguaje de consultas fuerte para que el equipo de finanzas realice conciliaciones contables en tiempo real.

### B. Almacenamiento de Objetos (Object Storage)
*   **Tecnología seleccionada:** Amazon S3 / Compatible.
*   **Casos de uso:** Archivos PDF e imágenes de documentos de identidad (KYC).
*   **Justificación:** Estimamos **3 TB** de almacenamiento para documentos KYC a 7 años. Guardar archivos binarios pesados directamente en tablas de base de datos SQL degradaría drásticamente el rendimiento de los índices, inflaría los backups y alentaría las consultas transaccionales. En su lugar, el archivo se sube directamente a un bucket de S3 y en PostgreSQL solo guardamos un string con la URL pública/firmada del recurso.

### C. Almacenamiento en Memoria / Caché
*   **Tecnología seleccionada:** Redis.
*   **Casos de uso:** Tasas de cambio del día (FX), listado de tiendas activas, catálogos de países y comisiones.
*   **Justificación:** Estas tablas son de lectura masiva y escritura extremadamente baja. Leer la tasa de cambio actual desde PostgreSQL en cada uno de los 400 requests en pico saturaría la base de datos. Guardar estos datos en caché RAM reduce las latencias a menos de 5ms y descarga por completo el motor de base de datos principal.

---

## 3. API Design (REST)

Utilizamos **REST** como protocolo para la API pública e interna de SendIt. Es ideal para backends móviles y web debido a que es un estándar ampliamente documentado, es *stateless* (sin estado en servidor, lo que facilita el balanceo de carga entre las 4 instancias activas) y mapea de forma natural las operaciones del negocio mediante verbos HTTP y payloads JSON.

### Endpoints del Sistema

| Módulo | Método | Endpoint | Payload / Query Params | Descripción |
| :--- | :---: | :--- | :--- | :--- |
| **Usuarios** | `POST` | `/users` | `{name, email, phone, country, role}` | Registra una cuenta de usuario (remitente o beneficiario). |
| | `POST` | `/auth/login` | `{email, password}` | Autentica al usuario y devuelve el token JWT de sesión. |
| | `GET` | `/users/{id}` | - | Recupera la información del perfil de un usuario específico. |
| **KYC** | `POST` | `/kyc` | `{userId, documentType, documentUrl}` | Registra la solicitud de verificación KYC de un usuario. |
| | `GET` | `/kyc/{userId}`| - | Consulta el estado del proceso KYC de un remitente. |
| **Beneficiarios** | `POST` | `/beneficiaries` | `{senderId, name, country, phone, accountInfo}` | Añade un nuevo beneficiario a la agenda del remitente. |
| | `GET` | `/beneficiaries`| `?senderId={id}` | Obtiene la lista de beneficiarios registrados de un remitente. |
| | `DELETE`| `/beneficiaries/{id}`| - | Elimina un beneficiario de la lista. |
| **Remesas** | `POST` | `/remittances` | `{senderId, beneficiaryId, originAmount, destCurrency}` | Crea una orden de remesa en estado `CREATED` y calcula el tipo de cambio y comisiones de Currencycloud. Retorna el identificador de la remesa. |
| | `GET` | `/remittances` | `?senderId={id}&status={status}` | Lista las remesas creadas por un remitente, con opción de filtrado. |
| | `GET` | `/remittances/{id}`| - | Consulta el estado actual y detalles de una remesa específica (para uso del cliente o cajero). |
| **Pagos** | `POST` | `/remittances/{id}/payment` | `{method, amount, currency, storeId}` | Registra el pago de la remesa. Si es digital, recibe la confirmación de la pasarela. Si es en efectivo, lo invoca el cajero en tienda física. Cambia el estado a `PAID` y luego a `AVAILABLE`. |
| | `GET` | `/payments/{id}` | - | Recupera los detalles de la transacción de pago. |
| **Retiros (Pickups)** | `GET` | `/remittances/{id}/pickup` | - | Valida la disponibilidad de la remesa para retiro en tienda física. |
| | `POST` | `/remittances/{id}/pickup` | `{cashierId, storeId, documentType, documentNumber}` | Registra la entrega física del efectivo en caja. Cambia el estado a `PICKED_UP`. Implementa lógica estricta de concurrencia para evitar cobros dobles. |
| **Tipo de Cambio (FX)** | `GET` | `/fx/rate` | `?originCurrency={curr}&destCurrency={curr}` | Obtiene la tasa de cambio actual negociada con Currencycloud (con caché Redis activa). |
| **Tiendas** | `GET` | `/stores` | `?country={country}` | Lista de tiendas SendIt disponibles en una región. |
| | `GET` | `/stores/{id}` | - | Obtiene la información y estado operativo de una tienda física. |
| **Finanzas** | `GET` | `/financial-transactions` | `?startDate={date}&endDate={date}` | Consulta el listado consolidado de transacciones financieras para auditoría de finanzas. |
| | `GET` | `/financial-reconciliation` | `?date={date}` | Ejecuta el reporte de balance diario entre saldos reportados vs fondos confirmados en cuentas. |
| **Notificaciones** | `POST`| `/notifications` | `{userId, type, message}` | Envía una alerta de forma asíncrona mediante Email, WhatsApp o Push Notification. |

### Control de Consistencia e Idempotencia en la API
Para evitar duplicados de transacciones de dinero por reintentos de red del cliente móvil (por ejemplo, enviar dos veces el pago de una remesa por presionar repetidamente el botón), todos los endpoints mutacionales (`POST` / `PUT`) financieros exigirán un header de control: **`X-Idempotency-Key`** (un UUID único autogenerado por el frontend). Si el servidor detecta una clave de idempotencia repetida en menos de 24 horas, no procesará la transacción y devolverá inmediatamente la respuesta que guardó en caché para el primer request.