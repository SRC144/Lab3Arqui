# E — Estimaciones del Sistema de Remesas SendIt

Este documento detalla la **Fase E (Estimaciones)** de la arquitectura del sistema de remesas **SendIt**, siguiendo la metodología estructurada de la guía **R.E.D.A.L.E.**. En este paso, se realizan los cálculos matemáticos para dimensionar las necesidades del sistema y garantizar un funcionamiento idóneo, con alto rendimiento y sin degradación del servicio bajo las cargas de trabajo esperadas.

---

## 1. Supuestos Iniciales del Negocio

Para modelar la infraestructura de SendIt como una plataforma de envío de remesas en expansión dentro de Latinoamérica (excluyendo Paraguay), se adoptan los siguientes supuestos operativos basados en la carga de mercado:

| Métrica de Negocio | Valor Estimado | Descripción / Justificación |
| :--- | :---: | :--- |
| **Usuarios Registrados** | $2,000,000$ | Base total de cuentas registradas en la plataforma. |
| **Usuarios Activos Mensuales (MAU)** | $600,000$ | Clientes que interactúan al menos una vez al mes. |
| **Usuarios Activos Diarios (DAU)** | $180,000$ | Clientes únicos interactuando en un día normal. |
| **Mobile DAU** | $140,000$ | Usuarios activos por la aplicación móvil (Canal Principal). |
| **Web DAU** | $40,000$ | Usuarios activos por la plataforma web. |
| **Tiendas Propias Activas** | $600$ | Sucursales de SendIt habilitadas para operaciones. |
| **Cajeros Activos** | $2,400$ | Personal de caja que opera de forma concurrente en tiendas. |
| **Supervisores de Tienda** | $600$ | Uno por tienda, encargado de auditar y resolver excepciones. |
| **Usuarios del Portal de Finanzas** | $50$ | Analistas internos de finanzas y conciliación contable. |
| **Remesas Creadas por Día** | $40,000$ | Volumen promedio de órdenes de envío generadas diariamente. |
| **Retiros (Pickups) por Día** | $30,000$ | Remesas cobradas físicamente en tiendas en un día. |
| **Nuevos Procesos KYC por Día** | $4,000$ | Nuevos registros que requieren verificación de identidad (KYC). |
| **Retención de Datos Financieros** | $7\text{ años}$ | Requisito regulatorio de conservación de registros contables. |

> *Nota sobre el comportamiento transaccional:* Un volumen de $40,000$ remesas diarias equivale a unas $1.2\text{ millones}$ al mes. Distribuido entre los $600,000$ MAU, representa un promedio de **2 operaciones mensuales por usuario activo**, una métrica realista de uso para envíos de apoyo familiar.

---

## 2. Estimación de Tráfico y Solicitudes por Segundo (RPS)

Para obtener el total de peticiones que el backend de SendIt procesa diariamente, analizamos el comportamiento del usuario por canal de interacción:

### A. Canal App Móvil (Mobile)
*   **Usuarios Activos Diarios (Mobile DAU):** $140,000$
*   **Sesiones promedio al día por usuario:** $1.5\text{ sesiones}$
*   **Total de sesiones diarias:**
    $$\text{Sesiones Mobile/Día} = 140,000 \times 1.5 = 210,000\text{ sesiones}$$
*   **Solicitudes (requests) por sesión:** $20\text{ requests}$ (flujo típico: login, consulta de tasas de cambio, listado de beneficiarios, creación de cotización, confirmación, etc.)
*   **Tráfico diario generado:**
    $$\text{Requests Mobile/Día} = 210,000 \times 20 = 4,200,000\text{ requests}$$

### B. Canal Web (Plataforma Web)
*   **Usuarios Activos Diarios (Web DAU):** $40,000$
*   **Sesiones promedio al día por usuario:** $1.2\text{ sesiones}$
*   **Total de sesiones diarias:**
    $$\text{Sesiones Web/Día} = 40,000 \times 1.2 = 48,000\text{ sesiones}$$
*   **Solicitudes (requests) por sesión:** $15\text{ requests}$ (interacción ligeramente menor que en mobile)
*   **Tráfico diario generado:**
    $$\text{Requests Web/Día} = 48,000 \times 15 = 720,000\text{ requests}$$

### C. Canal Físico (Tiendas / Aplicación de Caja y Supervisión)
En las sucursales propias, el tráfico no se mide por sesiones, sino por el volumen transaccional directo:
*   **Pagos presenciales de remesas:** Se asume que el **40% de las remesas creadas** ($40,000$) se pagan en efectivo o con tarjeta de forma presencial en caja.
    $$\text{Pagos presenciales} = 40,000 \times 40\% = 16,000\text{ transacciones/día}$$
*   **Retiros de efectivo (Pickups):** $30,000\text{ retiros/día}$
*   **Total de operaciones de caja diarias:**
    $$\text{Operaciones en Tienda/Día} = 16,000 + 30,000 = 46,000\text{ operaciones}$$
*   **Solicitudes por operación:** $11\text{ requests}$ en promedio (incluye: búsqueda de remesa, validación de estado, ingreso de datos de identificación oficial del receptor, confirmación de entrega física, generación y guardado de auditoría, e impresión de comprobante).
*   **Tráfico diario generado:**
    $$\text{Requests Tiendas/Día} = 46,000 \times 11 \approx 500,000\text{ requests}$$

### D. Canal Interno (Portal de Finanzas)
*   **Usuarios de Finanzas:** $50\text{ analistas}$
*   **Solicitudes por analista:** $400\text{ requests/día}$ (consultas pesadas, reportes de conciliación, auditoría)
*   **Tráfico diario generado:**
    $$\text{Requests Finanzas/Día} = 50 \times 400 = 20,000\text{ requests}$$

### E. Consolidación de Solicitudes Diarias
Sumando todos los canales obtenemos el flujo total de peticiones hacia nuestro backend:

$$\text{Requests Totales/Día} = 4,200,000 \text{ (Mobile)} + 720,000 \text{ (Web)} + 500,000 \text{ (Tiendas)} + 20,000 \text{ (Finanzas)} = 5,440,000$$

*   **Volumen consolidado diario:** **$\approx 5.5\text{ millones de solicitudes/día}$**

---

## 3. Peticiones por Segundo (RPS) y Picos de Carga

Con base en el volumen diario consolidado, calculamos los requerimientos de ancho de banda temporal y procesamiento en tiempo real:

### A. RPS Promedio
Un día contiene $86,400\text{ segundos}$.
$$\text{RPS Promedio} = \frac{5,500,000\text{ requests}}{86,400\text{ segundos}} \approx 63.66\text{ RPS}$$

*   **RPS Promedio Diseñado:** **$64\text{ RPS}$**

### B. RPS en Hora Pico (Peak RPS)
Los sistemas de remesas experimentan picos de tráfico muy marcados (por ejemplo, quincenas, fines de semana o después del horario laboral). Aplicando un **Factor de Pico conservador de $5\times$** para dimensionar los picos reales:
$$\text{RPS Pico} = 64\text{ RPS} \times 5 = 320\text{ RPS}$$

*   **RPS Máximo de Diseño (con un margen de seguridad del 25%):** **$400\text{ RPS}$**

### C. Dimensionamiento de Operaciones Críticas (Peak Workloads)
Ciertas transacciones complejas impactan la consistencia de datos y bases transaccionales. Estas se dimensionan de forma independiente para horas de pico operativo ($5\times$):

1.  **Creación de Remesas en Pico:**
    *   *Promedio:* $\frac{40,000\text{ creadas}}{86,400\text{ s}} \approx 0.46\text{ remesas/s}$
    *   *Pico ($5\times$):* $2.3\text{ remesas/s}$
    *   *Capacidad de Diseño:* **$5\text{ nuevas remesas por segundo}$**
2.  **Retiros de Dinero (Pickups) en Pico:**
    *   *Promedio:* $\frac{30,000\text{ retiros}}{86,400\text{ s}} \approx 0.35\text{ retiros/s}$
    *   *Pico ($5\times$):* $1.75\text{ retiros/s}$
    *   *Capacidad de Diseño:* **$3 \text{ a } 5\text{ retiros completados por segundo}$**
3.  **Inicios de Sesión (Logins/s):**
    *   *Promedio:* $\approx 3 \text{ a } 4\text{ logins/s}$
    *   *Pico ($5\times$):* $15 \text{ a } 20\text{ logins/s}$
    *   *Capacidad de Diseño:* **$25\text{ logins por segundo}$**

---

## 4. Estimación de Servidores Requeridos

En alineación con las buenas prácticas de diseño de sistemas, calculamos el número de servidores de aplicación requeridos:

*   **Supuesto de capacidad base:** Un servidor de aplicación optimizado (ej. máquina virtual de **4 vCPUs y 8-16 GB de RAM**) puede procesar de forma segura **$200\text{ RPS}$** de carga de trabajo promedio de SendIt, manteniendo el uso de CPU por debajo del $60\%$ y latencias menores a $200\text{ ms}$.
*   **Capacidad de Servidores para Carga Máxima:**
    $$\text{Instancias necesarias} = \frac{400\text{ Peak RPS}}{200\text{ RPS/servidor}} = 2\text{ instancias mínimo}$$

### Justificación de Alta Disponibilidad y Resiliencia ($N+1$)
Disponer de solo 2 servidores cumple matemáticamente con el pico de carga, pero presenta un riesgo crítico si uno de ellos falla. Para garantizar la resiliencia operativa:
*   Se despliegan **3 servidores activos** para asegurar redundancia ante fallas de hardware locales.
*   Se añade **1 servidor de tolerancia** ($N+1$) para actualizaciones continuas sin tiempo de inactividad, amortiguación de picos inesperados de tráfico de fin de mes o caídas de una zona de disponibilidad entera.

*   **Total de Servidores de Aplicación Recomendados:** **$4\text{ instancias de aplicación}$** balanceadas.

---

## 5. Estimación de Almacenamiento Requerido

El almacenamiento de SendIt se clasifica de forma estricta según el tipo de datos (Estructurados de negocio en base de datos SQL vs. Binarios no estructurados en Object Storage):

### A. Datos Transaccionales (SQL Principal)
Cada flujo completo de remesa se compone de múltiples entidades ligadas por integridad referencial. Estimamos el tamaño promedio de almacenamiento por flujo consolidado:

*   **Registro de Remesa (Remittance Metadata):** $3\text{ KB}$
*   **Registro de Pago (Payment):** $2\text{ KB}$
*   **Estatus FX y cotización (FX/Currencycloud):** $1\text{ KB}$
*   **Registro de Retiro en Efectivo (Pickup/Cashout):** $2\text{ KB}$
*   **Asiento Financiero de Conciliación:** $5\text{ KB}$
*   **Trazabilidad y Auditoría/Logs internos:** $15\text{ KB}$
*   **Logs de Notificaciones (WhatsApp, Email, App):** $2\text{ KB}$
*   **Metadatos de seguridad y firmas de estado:** $5\text{ KB}$
*   **Espacio Consolidado por Remesa:** **$\approx 35\text{ KB}$**

#### Crecimiento de Base de Datos SQL:
*   **Almacenamiento diario:**
    $$\text{Storage SQL Diario} = 40,000\text{ remesas} \times 35\text{ KB} = 1,400,000\text{ KB} \approx 1.4\text{ GB/día}$$
*   **Almacenamiento anual:**
    $$\text{Storage SQL Anual} = 1.4\text{ GB/día} \times 365 \approx 511\text{ GB} \approx 0.5\text{ TB/año}$$
*   **Histórico regulatorio obligatorio a 7 años:**
    $$\text{Storage SQL 7 Años} = 0.5\text{ TB} \times 7 \approx \mathbf{3.5\text{ TB}}$$

### B. Datos No Estructurados (KYC - Object Storage)
Para cumplir con las normas reguladoras internacionales antilavado, los clientes remitentes deben cargar documentos de identificación y comprobantes en formato digital (PDF o imágenes).
*   **Tamaño promedio de documentos KYC por usuario:** $1.5\text{ MB}$
*   **Total de usuarios registrados:** $2,000,000$
*   **Volumen total de almacenamiento KYC:**
    $$\text{Storage KYC Total} = 2,000,000\text{ usuarios} \times 1.5\text{ MB} = 3,000,000\text{ MB} \approx \mathbf{3.0\text{ TB}}$$

### C. Consolidación de Almacenamiento Lógico
*   **SQL Datos Transaccionales (7 años):** $3.6\text{ TB}$
*   **KYC Files (Object Storage):** $3.0\text{ TB}$
*   **Auditoría Adicional (Logs e históricos de sistema):** $1.0\text{ TB}$
*   **Metadatos de Usuarios y Beneficiarios:** $< 0.1\text{ TB}$
*   **Almacenamiento Lógico Total:** **$\approx 8\text{ TB}$**

#### Multiplicador de Infraestructura Física (Storage Físico):
Para operaciones de producción seguras, el almacenamiento de datos lógicos debe replicarse para evitar fallas, incluir índices de consulta rápidos, backups de retención fría y copias de recuperación ante desastres (DR). Aplicando un multiplicador industrial estándar de **$3\times$**:
$$\text{Storage Físico Requerido} = 8\text{ TB} \times 3 \approx \mathbf{24\text{ TB}}$$

*   **Capacidad de Almacenamiento Físico de Diseño:** **$20 \text{ a } 25\text{ TB}$**

---

## 6. Estimación de Ancho de Banda Requerido

Determinamos el flujo de datos por segundo que viaja hacia y desde nuestros servidores:

### A. Ancho de Banda de Entrada (Ingress/Upload)
*   **Normal Web/Mobile API Requests:** $5.5\text{ millones de solicitudes/día} \times 4\text{ KB (payload promedio)} \approx 22\text{ GB/día}$
*   **Carga de KYC digital:** $4,000\text{ nuevos KYC/día} \times 1.5\text{ MB} \approx 6\text{ GB/día}$
*   **Tránsito de entrada diario:** $22\text{ GB} + 6\text{ GB} = 28\text{ GB/día}$
*   **Velocidad de Entrada Promedio:**
    $$\text{Speed Ingress Promedio} = \frac{28\text{ GB}}{86,400\text{ s}} \approx 0.32\text{ MB/s} \approx 0.3\text{ MB/s}$$
*   **Velocidad de Entrada en Pico ($5\times$):**
    $$\text{Speed Ingress Pico} = 0.3\text{ MB/s} \times 5 \approx 1.5\text{ MB/s}$$
*   **Capacidad de Diseño de Entrada:** **$2\text{ MB/s}$**

### B. Ancho de Banda de Salida (Egress/Download)
*   **Payload de respuesta de la API:** Estimamos un promedio de **$12\text{ KB}$** por respuesta (los payloads son más grandes de salida debido a listados de remesas, estados financieros detallados y metadatos de usuario)
*   **Tránsito de salida diario:** $5.5\text{ millones de solicitudes/día} \times 12\text{ KB} \approx 66\text{ GB/día}$
*   **Velocidad de Salida Promedio:**
    $$\text{Speed Egress Promedio} = \frac{66\text{ GB}}{86,400\text{ s}} \approx 0.76\text{ MB/s} \approx 0.8\text{ MB/s}$$
*   **Velocidad de Salida en Pico ($5\times$):**
    $$\text{Speed Egress Pico} = 0.8\text{ MB/s} \times 5 \approx 4\text{ MB/s}$$
*   **Capacidad de Diseño de Salida:** **$5\text{ MB/s}$**

---

## 7. Conclusiones y Resumen para Diseño Arquitectónico

Consolidando los resultados obtenidos de la Fase E de SendIt:

| Métrica o Recurso | Estimación Promedio | Capacidad de Diseño en Pico (Target) |
| :--- | :---: | :---: |
| **Requests Diarios** | $5.5\text{ Millones}$ | - |
| **RPS Global** | $64\text{ RPS}$ | **$400\text{ RPS}$** |
| **Creación de Remesas** | $0.46\text{ remesas/s}$ | **$5\text{ remesas/s}$** |
| **Retiros de Dinero** | $0.35\text{ retiros/s}$ | **$3\text{ a } 5\text{ retiros/s}$** |
| **Inicios de Sesión (Logins)** | $3\text{ logins/s}$ | **$25\text{ logins/s}$** |
| **Servidores de Aplicación Mínimos** | $2\text{ instancias VM}$ | **$4\text{ instancias VM}$** ($N+1$ HA) |
| **Crecimiento SQL Transaccional** | $1.4\text{ GB/día}$ | **$0.5\text{ TB/año}$** |
| **Almacenamiento Lógico Total (7 años)** | - | **$\approx 8\text{ TB}$** (KYC + SQL + Auditoría) |
| **Almacenamiento Físico Consolidado** | - | **$20 \text{ a } 25\text{ TB}$** (Réplicas + Backups) |
| **Ancho de Banda de Entrada (Ingress)** | $0.3\text{ MB/s}$ | **$2\text{ MB/s}$** |
| **Ancho de Banda de Salida (Egress)** | $0.8\text{ MB/s}$ | **$5\text{ MB/s}$** |

### 📌 Decisión Arquitectónica Clave: Consistencia vs. Escalabilidad Brutal

El análisis matemático de la carga revela una conclusión valiosa: **SendIt no enfrenta un problema de volumen masivo de datos crudos o tráfico web** (un volumen de $400\text{ RPS}$ y $5$ transacciones por segundo en pico es sumamente moderado y fácil de procesar por plataformas modernas).

La verdadera dificultad arquitectónica reside en que **cada una de estas transacciones representa flujo de dinero real**. Por lo tanto, los esfuerzos del diseño de software deben priorizar estrictamente:

1.  **Consistencia fuerte e Inmediatez** en la base de datos relacional para evitar transacciones duplicadas o el doble cobro de remesas.
2.  **Mecanismos de Idempotencia rigurosos** para asegurar que fallas de red entre la app móvil y el servidor no dupliquen transacciones financieras de envío o pago.
3.  **Auditoría y Trazabilidad inalterable (Audit Trail)** en cada estado del ciclo de vida de la remesa.
4.  **Aislamiento de documentos KYC** en almacenamiento de objetos (Object Storage) para evitar la degradación del rendimiento de las consultas transaccionales de base de datos SQL relacional.
