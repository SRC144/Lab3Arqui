# SendIt — Backlog de Requerimientos (v4)

## Requerimientos Funcionales (RF)

**RF-01 — Registro de cuenta del remitente (v3)**
El sistema debe permitir al remitente crear una cuenta SendIt. La unicidad de la cuenta se determina por número de documento de identidad: no puede existir más de una cuenta activa asociada al mismo documento. Si el sistema detecta un documento ya asociado a una cuenta activa, debe rechazar el registro con un mensaje explícito indicando que ya existe una cuenta y ofrecer la opción de recuperación de acceso, sin revelar datos de la cuenta existente.

**RF-02 — Validación KYC del remitente (v4)**
El remitente debe completar exitosamente el KYC antes de crear su primera remesa. El sistema permite un máximo de 3 intentos de validación dentro de una ventana de 30 días calendario, notificando al remitente los intentos restantes tras cada fallo. Al agotar el tercer intento, la cuenta transiciona a `Bloqueada por KYC` (RF-30) y no puede crear remesas nuevas. La reactivación requiere revisión manual de Finanzas, en su función de Cumplimiento (no se crea un rol independiente; Cumplimiento es una función ejercida por el actor Finanzas ya definido en `USERS/`), quien puede autorizar un nuevo ciclo de intentos o mantener el bloqueo. Esta misma función de Cumplimiento dentro de Finanzas es la responsable de la revisión de volumen definida en RF-11.

**RF-03 — Registro de cuenta del beneficiario con validación simplificada (v3)**
El sistema debe permitir al beneficiario crear una cuenta con validación simplificada, verificando nombre completo, número de documento y una selfie de verificación facial contra el documento presentado. Si la verificación facial falla (no coincide o el documento es ilegible), el sistema debe rechazar la creación y permitir hasta 2 reintentos antes de exigir que el beneficiario complete el proceso presencialmente en una tienda SendIt con asistencia de un Cajero.

**RF-04 — Gestión de múltiples beneficiarios (v3)**
El remitente debe poder administrar múltiples beneficiarios, sin límite máximo de cantidad. Un beneficiario no puede eliminarse mientras tenga una remesa activa (no cerrada) asociada; el sistema debe rechazar la eliminación en ese caso e indicar la remesa que lo impide.

**RF-05 — Creación de remesa multicanal (v3)**
El remitente crea una remesa desde Mobile App, Web App o una tienda SendIt. En canales digitales la remesa permanece en estado `Creada` hasta completar el pago (RF-09); en tienda física, creación y pago se registran en la misma transacción presencial con asistencia del Cajero. Si el remitente inicia la creación en un canal digital y no completa el pago dentro de 24 horas, el sistema expira automáticamente la remesa y libera la tasa de cambio fijada (RF-07), sin requerir intervención manual.

**RF-06 — Selección de destino, monto y moneda (v3)**
El remitente debe poder indicar país de destino, monto y moneda de recepción. El sistema debe rechazar de inmediato la creación de la remesa si el país de destino es Paraguay, o si la región de un envío nacional no está entre las regiones habilitadas, devolviendo un código de rechazo explícito (`PAIS_NO_HABILITADO` o `REGION_NO_HABILITADA`) y un mensaje entendible para el remitente.

**RF-07 — Conversión de moneda con tasa fijada al crear la remesa (v3)**
El sistema debe realizar conversión de moneda cuando la moneda de origen y destino sean distintas. La tasa de cambio aplicada se congela en el momento de creación de la remesa y no varía durante el resto del ciclo de vida de la operación. El remitente puede cancelar la remesa antes de pagarla si no está de acuerdo con la tasa fijada, sin penalidad; una vez pagada, la tasa fijada es definitiva.

**RF-08 — Uso de Currencycloud para la conversión, con respaldo ante indisponibilidad (v3)**
El sistema debe utilizar Currencycloud para obtener la conversión de moneda. Si Currencycloud no está disponible al crear la remesa, el sistema permite crearla con una tasa referencial y confirma dicha tasa automáticamente en cuanto el servicio vuelva a responder, con un límite máximo de espera de 2 horas. Si al confirmarse la tasa real esta diverge más de 1% respecto a la referencial, el sistema debe notificar al remitente antes de habilitar el pago, dándole la opción de aceptar la nueva tasa o cancelar sin penalidad.

**RF-09 — Pago presencial en tienda (v3)**
El remitente paga presencialmente con efectivo o tarjeta. Si el pago con tarjeta es declinado, el Cajero ofrece el método alternativo (efectivo) sin recrear la remesa. Si el efectivo recibido no coincide exactamente con el monto a cobrar, el sistema no permite confirmar el pago hasta que el Cajero registre el monto exacto recibido; la remesa no transiciona a `Pagada` (RF-30) hasta esa coincidencia.

**RF-10 — Métodos de pago digital por país, mediante tabla de configuración externa (v4)**
El remitente paga digitalmente mediante los métodos habilitados para su país de origen. El mapeo país → métodos habilitados se gestiona como una tabla de configuración operativa, mantenida y actualizada por Producto/Finanzas fuera de este documento de requerimientos, editable sin despliegue de código. Este requerimiento no depende del contenido específico de esa tabla para considerarse completo; exige que el sistema:

1. Lea los métodos habilitados para el país del remitente desde dicha tabla de configuración en el momento del pago, sin necesidad de despliegue para reflejar cambios.
2. Si el remitente selecciona un método temporalmente no disponible, lo informe antes del cobro y ofrezca los métodos alternativos habilitados para ese país, sin cancelar la remesa.
3. Si un país de cobertura no tiene ningún método configurado, bloquee el pago digital para ese país y lo informe explícitamente, ofreciendo el pago presencial en tienda (RF-09) como alternativa.

El contenido país-por-país de la tabla (qué métodos aplican a cada país de cobertura) es un dato operativo mantenido por Producto/Finanzas, no una brecha de especificación: el comportamiento del sistema ante cualquier estado de esa tabla (completa, incompleta o vacía para un país) queda definido en los puntos 1-3.

**RF-11 — Remesas activas simultáneas, con límite provisional automático (v4)**
El remitente puede mantener múltiples remesas activas simultáneamente. Si supera 10 remesas activas (no cerradas) en una ventana de 30 días, el sistema:

1. Aplica automáticamente un límite provisional de 10 remesas activas simultáneas sobre esa cuenta, bloqueando la creación de remesas adicionales hasta que se resuelva la revisión.
2. Marca la cuenta para revisión de Cumplimiento (función ejercida por Finanzas, ver RF-02), notificando el caso con el detalle de las remesas activas.
3. Exige que Finanzas resuelva la revisión dentro de un plazo máximo de 48 horas hábiles desde la marca. Finanzas puede: mantener el límite provisional de 10, definir un límite distinto para esa cuenta (mayor o menor), o levantar el límite si determina que el volumen es legítimo.
4. Si el plazo de 48 horas hábiles se agota sin resolución de Finanzas, el límite provisional de 10 se mantiene automáticamente hasta que Finanzas se pronuncie, sin que la cuenta quede bloqueada de forma indefinida ni sin revisión.

**RF-12 — Consulta de remesas del remitente (v3)**
El remitente consulta el listado y detalle de sus remesas desde Mobile y Web, incluyendo estado (RF-30), monto, moneda, tasa aplicada y beneficiario asociado. Si una remesa está en estado de excepción (Rechazada, Bloqueada, Retiro rechazado), el sistema muestra una razón en lenguaje simple y, cuando aplique, la acción disponible para resolverlo (ej. reintentar KYC).

**RF-13 — Notificaciones multicanal con reintento (v3)**
El sistema debe notificar al remitente y beneficiario mediante aplicación, WhatsApp y correo electrónico. Si el envío falla por uno de estos canales, el sistema reintenta automáticamente por otro canal disponible. Si los tres canales fallan, la notificación se marca como `Pendiente de entrega` y el sistema reintenta el ciclo completo cada 15 minutos durante un máximo de 2 horas, tras lo cual escala como excepción visible para Supervisor (RF-23).

**RF-14 — Notificación de disponibilidad para retiro (v3)**
El beneficiario debe ser notificado en el momento en que la remesa alcanza el estado "Disponible para retiro" (RF-30), usando el mismo mecanismo de reintento multicanal definido en RF-13.

**RF-15 — Retiro en tienda habilitada de la región (v3)**
El beneficiario debe poder retirar el dinero en cualquier tienda SendIt habilitada dentro de su región. La disponibilidad de efectivo suficiente en la tienda es responsabilidad de Finanzas (RF-31): una tienda sin liquidez validada no queda habilitada para el retiro. Si el beneficiario se presenta en una tienda no habilitada, el sistema debe informarle las tiendas habilitadas más cercanas dentro de su región.

**RF-16 — Localización de remesa por el cajero (v3)**
El cajero localiza una remesa mediante número de referencia o documento del beneficiario. Si la referencia no corresponde a ninguna remesa activa, o corresponde a una remesa que no está en estado `Disponible para retiro` (RF-30), el sistema informa el motivo específico (no encontrada, aún no disponible, ya retirada, bloqueada) sin permitir continuar el flujo de entrega.

**RF-17 — Validación de identidad en el retiro, con rechazo ante no coincidencia (v3)**
El cajero debe verificar la identificación oficial y la referencia de la remesa antes de entregar efectivo. Si la identificación no coincide con el nombre registrado del beneficiario, o la referencia es inválida, el cajero rechaza el retiro y cierra el intento; el beneficiario puede reintentar en una visita posterior. Tras 3 intentos rechazados por identidad no coincidente sobre la misma remesa, el sistema bloquea temporalmente la remesa para retiro y la escala como excepción a Supervisor (RF-23).

**RF-18 — Registro de entrega de efectivo (v3)**
Al confirmarse el retiro, el sistema registra de forma inmutable: monto entregado, moneda, ID de remesa, cajero responsable, tienda, timestamp exacto y resultado de la validación de identidad (RF-17). Este registro es la evidencia mínima para la conciliación de Finanzas (RF-24) y la auditoría de Supervisor (RF-21).

**RF-19 — Trazabilidad de cajero y tienda (v3)**
Toda operación ejecutada por un Cajero (pago presencial RF-20, entrega de efectivo RF-18) registra: identificador del cajero, identificador de la tienda, timestamp de inicio y fin, y canal (presencial). El registro es consultable por Supervisor (RF-21) filtrando por cajero, tienda o rango de fechas.

**RF-20 — Registro de pagos presenciales (v3)**
El cajero registra un pago presencial indicando monto recibido, método (efectivo o tarjeta), moneda e ID de remesa. Si es en efectivo, el sistema exige coincidencia exacta con el monto exigido antes de confirmar (RF-09). Si es con tarjeta, el sistema espera la confirmación del procesador antes de marcar el pago como registrado, y permite reintentar si la transacción del procesador falla.

**RF-21 — Consulta de operaciones por el supervisor (v3)**
El supervisor consulta las operaciones de los cajeros de su(s) tienda(s) asignada(s), con filtros mínimos obligatorios: rango de fechas, cajero, tipo de operación (pago/retiro) y estado (normal/excepción, RF-23). El supervisor no consulta operaciones de tiendas fuera de su asignación, salvo permiso explícito de supervisión regional.

**RF-22 — Aprobación o reversión de operaciones por el supervisor (v3)**
El supervisor puede auditar operaciones de pago y retiro. Como resultado, puede: (a) marcar una operación como revisada/aprobada, o (b) revertir o anular una operación de cajero. Toda reversión genera automáticamente un evento visible para Finanzas (RF-24) con el detalle de la operación, el supervisor responsable y el motivo declarado; un supervisor no puede revertir una operación que él mismo aprobó previamente sobre la misma remesa (RNF-04).

**RF-23 — Revisión de operaciones con excepciones o inconsistencias (v3)**
El supervisor debe poder revisar operaciones marcadas por el sistema como excepción: retiro rechazado por identidad no coincidente (RF-17), remesa retenida por discrepancia financiera (RF-26), pago o retiro duplicado bloqueado (RF-28), o notificación no entregada tras agotar reintentos (RF-13). Toda excepción debe revisarse dentro de un plazo máximo de 24 horas hábiles desde su generación; las no atendidas en ese plazo se escalan automáticamente a un supervisor de mayor jerarquía o a Finanzas según el tipo.

**RF-24 — Consulta de movimientos financieros por Finanzas (v3)**
Finanzas consulta los movimientos financieros asociados a las remesas (pagos, conversiones, recargos, retiros) filtrando por rango de fechas, tienda, país, moneda y estado de la remesa. La consulta permite exportar resultados en un formato reconciliable (ej. CSV) para el reporte diario de reconciliación (RNF-17).

**RF-25 — Validación de fondos con bloqueo preventivo (v3)**
Finanzas debe poder validar que SendIt disponga de fondos suficientes para respaldar las remesas. Si los fondos resultan insuficientes, el sistema bloquea la creación de nuevas remesas hasta que Finanzas resuelva la situación. El bloqueo no afecta remesas ya pagadas y pendientes de retiro: estas continúan su ciclo de vida normal, dado que el fondeo insuficiente es un riesgo prospectivo, no retroactivo.

**RF-26 — Identificación de discrepancias financieras con bloqueo preventivo (v3)**
Finanzas identifica discrepancias entre el dinero esperado (remesas registradas) y el dinero disponible (conciliación bancaria/Currencycloud, RNF-13). Se considera discrepancia cualquier descuadre superior a USD 50 o al 0.5% del monto total conciliado en el período, lo que sea mayor. Al identificarse, el sistema bloquea automáticamente la creación de nuevas remesas hasta que Finanzas registre la resolución (ajuste contable, corrección de registro, o discrepancia aceptada como error de proveedor).

**RF-27 — Integridad del monto entregado al beneficiario (v3)**
El beneficiario debe recibir exactamente el monto y la moneda confirmados al crear la remesa (RF-07). Si por error operativo el monto entregado no coincide, el Cajero no puede cerrar el retiro (RF-18) hasta corregirlo, y el sistema registra el intento de descuadre como excepción para Supervisor (RF-23).

**RF-28 — Unicidad de retiro (v3)**
Al confirmarse el retiro (RF-17), el sistema ejecuta la transición de la remesa al estado `Retirada` (RF-30) como una operación atómica junto con el registro de validación de identidad y referencia, mediante un bloqueo transaccional sobre el identificador de la remesa. Cualquier segundo intento de confirmar el retiro sobre la misma remesa —desde el mismo cajero, otro cajero o cualquier canal— es rechazado automáticamente con el mensaje "Remesa ya retirada", sin depender de verificación manual. Ante dos confirmaciones simultáneas (condición de carrera), el sistema garantiza que solo la primera se procese.

**RF-29 — Recargo por volumen semanal (v3)**
A partir de la sexta remesa **pagada** (no solo creada) por el mismo remitente dentro de una semana calendario (lunes 00:00 a domingo 23:59, hora del país de origen), el sistema aplica un recargo fijo de USD 2. El recargo se define y contabiliza siempre en USD; si el remitente paga en moneda local, se convierte usando la misma tasa fijada para la remesa (RF-07). El recargo se aplica en el momento de confirmación del pago, no en la creación. Si la remesa que generó el recargo es cancelada o revertida (RF-22) antes del retiro, el sistema revierte automáticamente el recargo asociado.

**RF-30 — Ciclo de vida de la remesa (v3)**
El sistema debe mantener el estado actualizado de cada remesa durante todo su ciclo de vida: Creada → Pagada → Convertida → Disponible para retiro → Retirada → Cerrada, además de los estados de excepción Rechazada (RF-02), Bloqueada (RF-25/RF-26) y Retiro rechazado (RF-17). El sistema rechaza cualquier transición que no siga este orden (ej. de Creada directo a Retirada); solo un Supervisor, mediante una reversión auditada (RF-22), puede forzar una transición manual fuera del flujo estándar.

**RF-31 — Asignación de tienda con liquidez validada para el retiro (v3)**
Finanzas debe validar preventivamente que una tienda cuenta con efectivo suficiente antes de que dicha tienda quede habilitada para el retiro de una remesa específica. Se considera "efectivo suficiente" cuando el saldo disponible de la tienda cubre al menos el monto de la remesa más un colchón operativo definido por Finanzas; la validación se ejecuta en tiempo real en el momento en que la remesa alcanza el estado `Convertida`, no de forma periódica. Una remesa no debe llegar al estado "Disponible para retiro" en una tienda sin esta validación.

## Requerimientos No Funcionales (RNF)

**RNF-01 — Cifrado en tránsito y en reposo, con alcance PCI-DSS delimitado (v4)**
Toda la información personal y financiera debe protegerse mediante cifrado TLS 1.2 o superior en tránsito y AES-256 en reposo, como mínimo explícito. SendIt no captura ni almacena directamente el número completo de tarjeta ni datos sensibles de autenticación de tarjeta en ningún canal (digital o presencial): la captura y tokenización del dato de tarjeta se delega al procesador de pagos o a Currencycloud, según corresponda al método de pago. Bajo este diseño, el alcance de cumplimiento de SendIt corresponde a un modelo tipo SAQ A (o equivalente), no a un almacenamiento directo de datos de tarjeta. La certificación formal bajo el nivel de PCI-DSS que corresponda al volumen de transacciones de SendIt se completa en fases posteriores del proyecto, pero el criterio arquitectónico que delimita el alcance (no captura directa de datos de tarjeta) es exigible desde esta iteración.

**RNF-02 — Autenticación diferenciada por rol (v3)**
Todos los perfiles deben autenticarse antes de acceder a operaciones sensibles. Remitente y Beneficiario usan autenticación simple, con autenticación multifactor (MFA) disponible como opción. Cajero, Supervisor y Finanzas requieren MFA de forma obligatoria.

**RNF-03 — Autorización por función (v3)**
El sistema implementa control de acceso basado en roles (RBAC) con una matriz explícita de permisos por función (crear remesa, pagar, retirar, auditar, revertir, consultar movimientos) para cada rol (Remitente, Beneficiario, Cajero, Supervisor, Finanzas). Ningún usuario ejecuta una función fuera de la matriz de su rol. Todo intento de acceso fuera de la matriz se rechaza con código de error explícito y se registra como evento de seguridad (RNF-09).

**RNF-04 — Separación de responsabilidades (v3)**
Ninguna reversión de pago o retiro por parte de un Supervisor (RF-22) se ejecuta sin generar automáticamente un evento visible para Finanzas (RF-24), con el detalle de la operación revertida, el supervisor responsable y el motivo declarado. Un Supervisor no puede revertir una operación que él mismo aprobó previamente sobre la misma remesa. Finanzas puede marcar una reversión como "objetada" para escalamiento.

**RNF-05 — Consistencia de movimientos financieros (v3)**
Cada movimiento financiero (pago, conversión, recargo, retiro) se registra mediante una operación idempotente identificada por un ID de operación único. Un reintento con el mismo ID (timeout, reintento de red, doble clic) no genera un segundo registro ni duplica el monto. Toda repetición detectada queda evidenciada en el registro de auditoría (RNF-09).

**RNF-06 — Unicidad de pago y retiro (v3)**
El sistema debe garantizar, mediante control transaccional atómico sobre el estado de la remesa, que una remesa no pueda pagarse ni retirarse más de una vez, incluso ante solicitudes concurrentes desde distintos cajeros, tiendas o canales. Esta garantía debe validarse mediante pruebas de concurrencia (dos solicitudes simultáneas sobre la misma remesa) antes de considerarse cumplida.

**RNF-07 — Integridad de monto y tasa fijados al crear la remesa (v3)**
El monto, la moneda y la tasa de cambio confirmados al crear la remesa deben mantenerse consistentes y sin variación durante el resto del ciclo de vida de la operación (RF-07), salvo el escenario explícito de re-confirmación de tasa referencial ante indisponibilidad de Currencycloud (RF-08), único caso permitido de ajuste posterior a la creación.

**RNF-08 — Trazabilidad de operación (v3)**
El sistema registra, para cada operación (creación, pago, conversión, notificación, retiro, reversión), quién la realizó, cuándo (timestamp con precisión de segundo) y desde qué canal o tienda. El registro se almacena en el mismo mecanismo append-only con retención mínima de 5 años definido en RNF-09, y es la fuente de datos para las consultas de Supervisor (RF-21) y Finanzas (RF-24).

**RNF-09 — Auditoría con historial verificable (v3)**
El historial de acciones de Cajero, Supervisor y Finanzas se almacena en un registro de solo escritura (append-only), no editable ni eliminable por ningún rol, con retención mínima de 5 años. Cada entrada incluye: actor, rol, acción, remesa afectada, timestamp, canal/tienda de origen y resultado. Finanzas y Supervisor pueden exportar el historial para auditoría regulatoria sin alterar el registro original.

**RNF-10 — Recuperación ante fallos sin duplicados (v3)**
Toda operación crítica (creación de remesa, pago, conversión, retiro) se ejecuta con una clave de idempotencia generada por el cliente (app, web, sistema de tienda) y validada por el servidor. Ante timeout, caída o reintento automático con la misma clave, el sistema devuelve el resultado de la operación original sin reejecutarla. La garantía se verifica mediante prueba de reintento controlado (enviar la misma operación dos veces).

**RNF-11 — Disponibilidad por canal, con umbral inicial cuantificado (v4)**
Una falla en un canal (por ejemplo, Web) no debe impedir que los demás canales continúen operando, siempre que sus dependencias estén disponibles. Como umbral inicial de trabajo, cada canal (Mobile, Web, sistema de tienda) debe mantener una disponibilidad mensual mínima de 99.5%, con un tiempo máximo de recuperación ante caída de 30 minutos. Este umbral es una estimación inicial sujeta a ajuste formal en la fase de Estimación (E) del proyecto, pero rige como criterio de aceptación verificable mientras no se reemplace por un valor revisado.

**RNF-12 — Consistencia de estado entre canales (v3)**
Una remesa creada en Mobile refleja el mismo estado (RF-30) al consultarse desde Web, tienda o Finanzas, dado que todos los canales leen del mismo origen de estado en el servidor definido en RNF-18. Ante una consulta concurrente con una actualización de estado en curso, el canal recibe el estado confirmado más reciente, nunca un estado intermedio o en conflicto.

**RNF-13 — Consistencia con proveedores externos (v3)**
Los movimientos de conversión vía Currencycloud (monto, tasa aplicada, timestamp, ID de transacción del proveedor) se concilian automáticamente contra el registro interno de cada remesa cada 24 horas. Todo descuadre detectado genera una discrepancia financiera visible para Finanzas (RF-26), incluyendo el ID de remesa y el detalle del descuadre.

**RNF-14 — Enmascaramiento de datos sensibles (v3)**
Los datos sensibles (documento de identidad, montos) deben mostrarse enmascarados en pantallas y registros (logs), salvo para el rol dueño de la operación correspondiente. El desenmascaramiento debe quedar registrado como evento de auditoría (RNF-09), indicando quién accedió al dato completo y cuándo.

**RNF-15 — Escalabilidad, con volúmenes objetivo iniciales (v4)**
El sistema debe poder incrementar usuarios, tiendas, países y remesas sin requerir un rediseño completo. Como volúmenes objetivo iniciales de trabajo, el sistema debe soportar al menos 200 tiendas activas y 500 solicitudes por segundo (RPS) en los flujos críticos (creación de remesa, pago, retiro) sin degradación del servicio, sin requerir un rediseño de arquitectura. Estos volúmenes son una estimación inicial sujeta a ajuste formal en la fase de Estimación (E) del proyecto, pero rigen como criterio de aceptación verificable mientras no se reemplacen por valores revisados.

**RNF-16 — Concurrencia sobre una misma remesa (v3)**
El sistema aplica un bloqueo sobre el registro de una remesa durante cualquier operación que module su estado (pago, conversión, retiro, reversión). Mientras una operación esté en curso, cualquier otra solicitud concurrente sobre la misma remesa espera la liberación del bloqueo o es rechazada con "operación en curso"; nunca se procesan en paralelo.

**RNF-17 — Consistencia financiera reconciliable (v3)**
Finanzas dispone de un reporte diario que reconcilia el total recibido de remitentes, el total convertido y el total entregado a beneficiarios, identificando automáticamente cualquier remesa cuyo monto pagado no coincida con el monto retirado más comisiones y recargos aplicables. Toda discrepancia detectada alimenta el mecanismo de bloqueo preventivo de RF-26.

**RNF-18 — Consistencia entre canales (v3)**
El estado de negocio de una remesa (RF-30) reside en una única fuente de verdad del lado del servidor. Mobile, Web y el sistema de tienda son clientes de esa fuente y no mantienen copias locales persistentes del estado más allá del tiempo de sesión. Cualquier consulta desde cualquier canal refleja el estado más reciente confirmado por el servidor.

## Puntos pendientes explícitos

- **RF-10:** el contenido país-por-país de la tabla de métodos de pago digital es un dato operativo mantenido por Producto/Finanzas fuera de este documento; el comportamiento del sistema ante cualquier estado de esa tabla ya queda definido en el requerimiento y no depende de completar la tabla para considerarse una especificación cerrada.
- **RF-11:** el límite provisional (10) y el plazo de revisión (48 horas hábiles) son valores de trabajo definidos en esta iteración; Finanzas puede ajustar el límite específico por cuenta tras la revisión, dentro del mecanismo ya definido.
- **RNF-01:** la certificación formal del nivel de PCI-DSS aplicable se completa en fases posteriores; el criterio arquitectónico que delimita el alcance (no captura directa de datos de tarjeta) rige desde esta iteración.
- **RNF-11 / RNF-15:** los umbrales de disponibilidad (99.5%, 30 min de recuperación) y escalabilidad (200 tiendas, 500 RPS) son estimaciones iniciales de trabajo: quedan sujetas a revisión formal en la fase de Estimación (E), pero son verificables desde esta iteración.
