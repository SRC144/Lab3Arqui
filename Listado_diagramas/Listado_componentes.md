# L — Componentes del Sistema SendIt

Este documento detalla la **Fase L (Listar los componentes)** de la arquitectura de **SendIt**. Aquí se definen los bloques lógicos e infraestructura física que componen el sistema, sirviendo como mapa de ruta para la implementación técnica.

La arquitectura se detalla visualmente en los dos diagramas adjuntos en la carpeta del repositorio:
*   **`DA_1.png` (Flujo General de Datos):** Muestra el camino secuencial que sigue una remesa desde el remitente (origen), pasando por la API de SendIt, hasta el retiro físico por parte del beneficiario (destino).
*   **`DA_2.png` (Detalle de la Arquitectura del Monolito Modular):** Muestra el diseño interno de la API de SendIt, los controles de seguridad de frontera, la segregación de base de datos y la gestión asíncrona de eventos.

---

## 1. Catálogo de Componentes de Infraestructura

Basado en el diseño y en los diagramas adjuntos, la infraestructura se compone de los siguientes bloques esenciales:

| Componente | Rol en la Arquitectura | Justificación / Carga |
| :--- | :--- | :--- |
| **Load Balancer** | Balanceador de tráfico HTTPS | Distribuye de manera equitativa las solicitudes de los clientes entre las 4 instancias activas de aplicación para asegurar alta disponibilidad. |
| **Application Server** | API backend monolítica | Aloja y ejecuta el código del sistema estructurado de forma modular (remesas, usuarios, conciliaciones). |
| **Primary Database (SQL)** | PostgreSQL principal | Almacén transaccional centralizado con consistencia fuerte ACID para todas las operaciones de dinero real. |
| **Read Replicas (SQL)** | PostgreSQL de lectura | Réplicas secundarias de bases de datos que absorben las consultas pesadas de históricos y reportes para Finanzas. |
| **Redis Cache** | Almacenamiento en memoria | Guarda las tasas de cambio de Currencycloud y catálogos de países activos para evitar accesos repetitivos a SQL. |
| **Object Storage (S3)** | Almacenamiento de archivos | Repositorio seguro para almacenar de forma escalable los documentos PDF e imágenes de procesos KYC de usuarios. |
| **BUS de Eventos / Message Queue** | Cola de mensajería asíncrona | Desacopla tareas que no requieren consistencia inmediata (notificaciones push, WhatsApp, correos) para no ralentizar el hilo principal. |

---

## 2. Componentes de Software (Módulos de la API)

Internamente, el **Monolito Modular** de SendIt organiza la lógica de negocio en módulos lógicos con responsabilidades independientes:

*   **Autenticación y Autorización:** Controla el acceso de frontera según el rol del usuario (Remitente, Beneficiario, Cajero, Supervisor, Finanzas).
*   **Control de Idempotencia:** Valida la clave única `X-Idempotency-Key` antes de pasar la solicitud a la gestión de remesas, impidiendo que fallas de red generen cobros o envíos duplicados.
*   **Gestión de Remesas:** Procesa el estado, montos, comisiones y monedas de cada orden de envío.
*   **Usuarios y KYC:** Registra perfiles y gestiona las solicitudes de identidad subiendo archivos hacia S3.
*   **Registro de Dinero Recibido (Pagos):** Procesa los ingresos de efectivo en tiendas o confirmaciones de pasarelas de pago online.
*   **Retiro de Efectivo (Pickups):** Módulo sumamente crítico que valida identidades y registra la entrega física de dinero en tienda, impidiendo atómicamente el doble cobro.
*   **Registro Financiero / Conciliación:** Permite a Finanzas monitorear balances y conciliar fondos esperados contra fondos reales disponibles.
*   **Supervisor de Excepciones:** Permite auditar y resolver de forma manual alertas de seguridad u órdenes bloqueadas.
*   **Cambio de Moneda (FX):** Módulo de interfaz directa con Currencycloud para la cotización de tasas cambiarias de forma segura.
