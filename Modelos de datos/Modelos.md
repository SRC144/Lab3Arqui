# A — Modelo de Datos SendIt

Este documento define la estructura lógica de los datos de **SendIt** y el ciclo de vida de las remesas. Se han organizado las entidades en tablas de metadatos (diccionario de datos) en lugar de scripts SQL, facilitando su lectura técnica.

---

## 1. Diccionario de Datos (Tablas y Campos)

### Tabla: Users
Almacena las cuentas de todos los actores del sistema (remitentes, beneficiarios, cajeros, supervisores y analistas de finanzas).

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador único autogenerado. |
| **name** | VARCHAR(255) | Not Null | Nombre completo del usuario. |
| **email** | VARCHAR(255) | Unique, Not Null | Correo electrónico de acceso. |
| **phone** | VARCHAR(50) | Not Null | Número de teléfono de contacto. |
| **document_number** | VARCHAR(50) | Unique, Not Null | Identificación oficial (DNI, pasaporte, etc.). |
| **country** | VARCHAR(100) | Not Null | País de residencia/registro. |
| **role** | VARCHAR(50) | Not Null | Rol en el sistema: `SENDER`, `BENEFICIARY`, `CASHIER`, `SUPERVISOR`, `FINANCE`. |
| **created_at** | TIMESTAMP | Default NOW | Fecha y hora de registro. |

### Tabla: KYC
Guarda la trazabilidad de la validación de identidad obligatoria para los remitentes.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador del registro KYC. |
| **user_id** | UUID | Foreign Key (Users.id) | Usuario al que pertenece el proceso. |
| **status** | VARCHAR(50) | Not Null | Estado del proceso: `PENDING`, `APPROVED`, `REJECTED`. |
| **document_url** | VARCHAR(2048) | Not Null | Enlace seguro del documento de identidad almacenado en S3. |
| **verified_at** | TIMESTAMP | Nullable | Fecha de validación de la identidad. |
| **created_at** | TIMESTAMP | Default NOW | Fecha de envío de documentos. |

### Tabla: Beneficiaries
Relaciona a los remitentes con sus beneficiarios frecuentes para agilizar el proceso de envío.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador de la relación. |
| **sender_id** | UUID | Foreign Key (Users.id) | Usuario remitente que guarda el contacto. |
| **beneficiary_id** | UUID | Foreign Key (Users.id) | Usuario beneficiario asociado. |
| **created_at** | TIMESTAMP | Default NOW | Fecha de registro en la agenda. |

### Tabla: Remittances
Entidad principal del negocio. Registra los términos, montos y estados de cada orden de envío de dinero.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador único de la remesa. |
| **sender_id** | UUID | Foreign Key (Users.id) | Remitente que origina la transacción. |
| **beneficiary_id** | UUID | Foreign Key (Users.id) | Beneficiario que recibirá los fondos. |
| **origin_country** | VARCHAR(100) | Not Null | País de origen de los fondos. |
| **destination_country**| VARCHAR(100) | Not Null | País destino donde se cobrará la remesa. |
| **origin_amount** | DECIMAL(18, 4)| Not Null, > 0 | Monto entregado por el remitente. |
| **origin_currency** | VARCHAR(3) | Not Null (ISO 4217) | Moneda entregada en origen. |
| **destination_amount**| DECIMAL(18, 4)| Not Null, > 0 | Monto final que se entregará al beneficiario. |
| **destination_currency**| VARCHAR(3) | Not Null (ISO 4217) | Moneda en la que se pagará el retiro. |
| **exchange_rate** | DECIMAL(12, 6)| Not Null, > 0 | Tasa de cambio aplicada (integración Currencycloud). |
| **fee** | DECIMAL(18, 4)| Default 0 | Comisión cobrada por el servicio. |
| **status** | VARCHAR(50) | Not Null | Estado de la remesa (ver ciclo de vida). |
| **created_at** | TIMESTAMP | Default NOW | Fecha de creación del registro de remesa. |
| **paid_at** | TIMESTAMP | Nullable | Fecha en que se procesó el pago de origen. |
| **available_at** | TIMESTAMP | Nullable | Fecha en que el dinero quedó libre para retiro. |
| **picked_up_at** | TIMESTAMP | Nullable | Fecha en que el beneficiario cobró el efectivo. |

### Tabla: Payments
Detalla el cobro recibido por SendIt de parte del remitente para respaldar el envío.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador del pago. |
| **remittance_id** | UUID | Foreign Key (Remittances.id) | Remesa asociada al pago. |
| **method** | VARCHAR(50) | Not Null | Medio de pago: `CASH`, `CREDIT_CARD`, `DEBIT_CARD`, `BANK_TRANSFER`, `DIGITAL_WALLET`. |
| **amount** | DECIMAL(18, 4)| Not Null, > 0 | Monto total procesado. |
| **currency** | VARCHAR(3) | Not Null (ISO 4217) | Moneda del pago recibido. |
| **status** | VARCHAR(50) | Not Null | Estado del cobro: `PENDING`, `CONFIRMED`, `FAILED`. |
| **store_id** | UUID | Foreign Key (Stores.id), Null | Tienda física de cobro (NULL si el pago fue online). |
| **created_at** | TIMESTAMP | Default NOW | Fecha de cobro/procesamiento. |

### Tabla: Pickups
Registra la entrega física del dinero en efectivo al beneficiario en tiendas propias de SendIt.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador del retiro. |
| **remittance_id** | UUID | Foreign Key (Remittances.id) | Remesa que se está liquidando. |
| **store_id** | UUID | Foreign Key (Stores.id) | Sucursal física donde se retira el efectivo. |
| **cashier_id** | UUID | Foreign Key (Users.id) | Cajero de tienda que ejecuta la transacción. |
| **amount** | DECIMAL(18, 4)| Not Null, > 0 | Monto exacto en efectivo entregado. |
| **currency** | VARCHAR(3) | Not Null (ISO 4217) | Moneda entregada al beneficiario. |
| **created_at** | TIMESTAMP | Default NOW | Fecha y hora exacta de la entrega del dinero. |

### Tabla: Stores
Catálogo de sucursales físicas habilitadas para cobros y retiros.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador de la tienda. |
| **country** | VARCHAR(100) | Not Null | País de ubicación. |
| **region** | VARCHAR(100) | Not Null | Provincia, departamento o estado regional. |
| **address** | TEXT | Not Null | Dirección física completa de la sucursal. |
| **status** | VARCHAR(50) | Not Null | Estado operativo: `ACTIVE`, `INACTIVE`. |

### Tabla: FinancialTransactions
Libro contable auxiliar para conciliación en tiempo real por el área de finanzas.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador del movimiento. |
| **remittance_id** | UUID | Foreign Key (Remittances.id) | Remesa relacionada a la operación contable. |
| **type** | VARCHAR(50) | Not Null | Tipo de asiento: `RECEIPT`, `DISBURSEMENT`, `FEE_INCOME`, `FX_MARGIN`, `RECONCILIATION_ADJUSTMENT`. |
| **amount** | DECIMAL(18, 4)| Not Null | Monto que afecta el balance (puede ser negativo). |
| **currency** | VARCHAR(3) | Not Null (ISO 4217) | Moneda de la transacción. |
| **status** | VARCHAR(50) | Not Null | Estado del asiento: `PENDING`, `POSTED`, `RECONCILED`. |
| **reference** | VARCHAR(255) | Unique, Not Null | Código de conciliación bancaria o corte de caja. |
| **created_at** | TIMESTAMP | Default NOW | Fecha del asiento contable. |

### Tabla: Audit
Historial inalterable de acciones de usuarios con privilegios dentro del backend de SendIt.

| Campo | Tipo de Dato | Restricción / Relación | Descripción |
| :--- | :--- | :--- | :--- |
| **id** | UUID | Primary Key | Identificador del log de auditoría. |
| **user_id** | UUID | Foreign Key (Users.id), Null | Usuario que realizó la acción (NULL si es de sistema). |
| **action** | VARCHAR(255) | Not Null | Acción ejecutada (ej. `CREATE_REMITTANCE`, `CONFIRM_PICKUP`). |
| **entity** | VARCHAR(100) | Not Null | Nombre de la entidad modificada (ej. `remittances`). |
| **entity_id** | UUID | Not Null | Identificador de la fila afectada. |
| **channel** | VARCHAR(50) | Not Null | Canal de origen: `MOBILE`, `WEB`, `STORE_APP`, `FINANCE_PORTAL`, `SYSTEM`. |
| **timestamp** | TIMESTAMP | Default NOW | Momento exacto del cambio. |

---

## 2. Ciclo de Vida de la Remesa y Transiciones de Estado

El estado de cada remesa regula de forma estricta qué operaciones se permiten ejecutar sobre ella, evitando inconsistencias o cobros dobles en base de datos.

### Diagrama de Estados

Este diagrama de estados utiliza sintaxis nativa de **Mermaid.js**. GitHub lo renderizará automáticamente como un flujo visual al subir tu archivo `.md`:

```mermaid
stateDiagram-v2
    [*] --> CREATED : Creación de orden
    
    CREATED --> PENDING_PAYMENT : Cotización aceptada
    CREATED --> CANCELLED : Cancelación por usuario
    
    PENDING_PAYMENT --> PAID : Pago confirmado (digital / tienda)
    PENDING_PAYMENT --> EXPIRED : Tiempo límite de pago superado
    PENDING_PAYMENT --> CANCELLED : Anulación de orden
    
    PAID --> AVAILABLE : Fondos confirmados y autorizados por Finanzas
    PAID --> CANCELLED : Reembolso/Reclamación aprobada
    
    AVAILABLE --> PICKED_UP : Efectivo entregado en tienda por cajero
    AVAILABLE --> CANCELLED : Cancelación y reembolso excepcional
    
    PICKED_UP --> [*] : Cierre del ciclo de vida
Reglas de Transiciones de Estado
CREATED: La remesa se genera cuando el usuario cotiza montos y tasas. Solo puede pasar a PENDING_PAYMENT (si el usuario avanza) o a CANCELLED (si descarta la cotización).
PENDING_PAYMENT: La orden queda en espera de pago. Si la pasarela confirma el cobro digital o el cajero procesa el pago físico en tienda, transiciona inmediatamente a PAID. Si el tiempo de expiración expira sin registrar pago, pasa a EXPIRED.
PAID: El remitente ya pagó, pero el dinero se encuentra retenido internamente hasta validar la liquidez diaria. Si existe un reclamo inmediato o error administrativo, pasa a CANCELLED para devolver los fondos.
AVAILABLE: Finanzas libera el cobro. El beneficiario puede acercarse a cualquier tienda SendIt habilitada. El estado solo puede cambiar a PICKED_UP tras la entrega del efectivo, o volver a CANCELLED si se solicita una devolución oficial antes del cobro.
PICKED_UP: El cajero entrega el dinero. Esta transición se ejecuta de forma atómica en base de datos. Una vez guardado el estado PICKED_UP, es un estado terminal y la remesa queda bloqueada para evitar cualquier reintento de cobro.
