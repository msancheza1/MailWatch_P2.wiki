# Informe del Sprint 2 — MailWatch

## 1. Información general

| Campo | Información |
|---|---|
| Proyecto | MailWatch — Proyecto Integrador 2 |
| Entrega | Sprint 2 — MVP versión 2 |
| Periodo | Del 9 al 21 de octubre de 2026 |
| Product Owner | Milena Araque |
| Scrum Master | Mariana Sánchez |
| Repositorio | [MailWatch_P2](https://github.com/msancheza1/MailWatch_P2) |
| Guía de la entrega | [Documento maestro del Sprint 2](https://drive.google.com/file/d/1wmMFRqz1IMuqlVeASza2-OvqPdQ03Vph/view) |

Este informe presenta el alcance, los avances, la gestión del trabajo, la segunda versión del caso de negocio, la estrategia de pruebas y el protocolo de usabilidad de MailWatch. Su estructura responde al documento maestro: caso de negocio (20 %), pruebas automáticas (20 %), protocolo de usabilidad (10 %), desarrollo del MVP V2 (30 %) y presentación (20 %).

**Criterio de documentación:** las fechas, los roles y las reuniones corresponden a información suministrada por el equipo. Los avances técnicos se contrastaron con el repositorio. Los presupuestos y las tarifas son una propuesta de planeación pendiente de aprobación; no representan gastos ejecutados ni precios comerciales vigentes. El estado de los issues se consultó el 25 de octubre de 2026 y no constituye una reconstrucción exacta del tablero al cierre del día 21.

## 2. Resumen ejecutivo y objetivo del sprint

El Sprint 2 se orientó a mejorar la interacción del usuario con los resultados del análisis de correos, incorporar la configuración de sensibilidad y fortalecer el acceso mediante registro e inicio de sesión. También se integraron alertas y retroalimentación sobre clasificaciones, funcionalidades originalmente etiquetadas para un sprint posterior.

**Objetivo del sprint, formulado para este informe:** consolidar una segunda versión de MailWatch que permita acceder al sistema, analizar correos de prueba, comprender los indicadores detectados y ajustar el nivel de protección, conservando la información necesaria para revisar resultados y reportar clasificaciones incorrectas.

La revisión evidencia implementación y pruebas automatizadas en varios componentes. Sin embargo, el cierre de una historia en el tablero no garantiza por sí solo el cumplimiento de todos sus criterios: se identificaron pendientes en administración de cuarentena, presentación del puntaje y trazabilidad del backlog.

### 2.1 Visión del producto y alcance actual

La visión comercial es ofrecer una aplicación instalada en el computador que funcione en segundo plano y ayude a administrar y analizar el correo mediante una licencia anual. Esta visión requiere completar y validar el empaquetado de escritorio, la operación en segundo plano y la integración con correo real.

El MVP revisado utiliza correos de un dataset y una cuarentena simulada. No debe presentarse como una integración completa con Gmail ni como un sistema que ya modifica los mensajes del buzón real. La historia [US-12 — Gmail mediante OAuth 2.0](https://github.com/msancheza1/MailWatch_P2/issues/14) permanece abierta.

## 3. Alcance, desarrollo y backlog

### 3.1 Historias identificadas con la etiqueta Sprint 2

Los responsables corresponden a las asignaciones visibles en los issues; no sustituyen la distribución interna de tareas que haya definido el equipo.

| Historia | Responsable en GitHub | Estado del issue consultado | Evidencia y balance funcional |
|---|---|---|---|
| [US-04 — Explicación de la clasificación](https://github.com/msancheza1/MailWatch_P2/issues/6) | hyanesd | Cerrado | La interfaz muestra categorías e indicadores en español y el número de indicadores. Falta confirmar el criterio de puntaje de riesgo: el conteo mostrado no acredita por sí solo un puntaje definido y validado. |
| [US-06 — Configuración de sensibilidad](https://github.com/msancheza1/MailWatch_P2/issues/8) | JuanMartinez1906 | Cerrado | Se guarda el modo estándar o estricto y se aplica al análisis. Hay pruebas del cambio de clasificación y del rechazo de valores inválidos. La configuración observada es global, no individual por usuario. |
| [US-07 — Administración de cuarentena](https://github.com/msancheza1/MailWatch_P2/issues/9) | hyanesd | Cerrado | Se evidencia consulta de cuarentena y motivos. No se encontraron acciones de liberación o eliminación manual en el controlador ni en la interfaz revisados. Cumplimiento parcial respecto a lo descrito en la historia. |
| [US-13 — Registro de usuario](https://github.com/msancheza1/MailWatch_P2/issues/40) | josemisanfer | Cerrado | Registro con validaciones, normalización del correo, rechazo de duplicados y almacenamiento de contraseñas mediante hash con sal. |
| [US-14 — Inicio de sesión](https://github.com/msancheza1/MailWatch_P2/issues/42) | OsoRr10 | Cerrado | Validación de credenciales, creación de sesión, acceso protegido y cierre de sesión. El acceso correcto está cubierto por la suite de registro; debe completarse la trazabilidad de la prueba de contraseña incorrecta. |

### 3.2 Funcionalidades adicionales integradas

| Funcionalidad | Avance | Consideración de alcance |
|---|---|---|
| [US-08 — Retroalimentación](https://github.com/msancheza1/MailWatch_P2/issues/10) | Permite marcar correos como seguros o peligrosos y conservar la valoración, su historial y el usuario asociado. | El issue conserva la etiqueta `sprint-3`; se debe registrar si fue un adelanto o un cambio aprobado de alcance. |
| [US-09 — Alertas](https://github.com/msancheza1/MailWatch_P2/issues/11) | Presenta nivel de riesgo, indicadores y acción recomendada; los correos de riesgo alto generan una alerta. | El issue conserva la etiqueta `sprint-3`; requiere la misma conciliación documental. |
| Interfaz de revisión | Búsqueda, filtros, paginación, mensajes de operación y categorías en español. | Apoya el uso del MVP; no equivale a una evaluación de usabilidad ejecutada. |

La retroalimentación se almacena separada del análisis automático. Marcar un correo como seguro no lo libera de cuarentena, no modifica automáticamente las reglas y no implica reentrenamiento del sistema.

### 3.3 Implementación técnica

La implementación revisada contiene una interfaz React con TypeScript y Vite, un backend NestJS con TypeScript y persistencia PostgreSQL. Incluye migraciones para correos, análisis, cuarentena, autenticación, configuración y retroalimentación.

El análisis combina indicadores de palabras, dominio y enlaces. Con sensibilidad estándar, tres o más indicadores producen riesgo alto; con sensibilidad estricta, el umbral de riesgo alto baja a dos. Esto permite demostrar el efecto de la configuración sobre un mismo correo, pero no representa una probabilidad estadística de phishing.

El README principal aún menciona FastAPI y Python, por lo que debe actualizarse para reflejar la implementación vigente. La presencia de Electron como dependencia tampoco acredita por sí sola una aplicación de escritorio empaquetada y operativa en segundo plano.

**Evidencias:** [backend](https://github.com/msancheza1/MailWatch_P2/tree/main/backend), [frontend](https://github.com/msancheza1/MailWatch_P2/tree/main/frontend), [migraciones](https://github.com/msancheza1/MailWatch_P2/tree/main/database/migrations) y [commit denominado Sprint 2](https://github.com/msancheza1/MailWatch_P2/commit/9f0a09a0252bee84afa0652598b510881bc03e8a).

### 3.4 Gestión del backlog y cierre

Las cinco historias con etiqueta `sprint-2` aparecen cerradas en la consulta. Esta cifra describe el tablero y **no debe interpretarse como 100 % de cumplimiento funcional**. Se deben resolver las siguientes inconsistencias:

- Varias historias etiquetadas como Sprint 2 continúan asociadas al milestone «Sprint 1 - MVP V1».
- US-07 está cerrada, mientras [CP-US07-01 — Liberar correo](https://github.com/msancheza1/MailWatch_P2/issues/34) permanece abierto y las acciones manuales no se evidencian en el código revisado.
- US-08 está cerrada, pero [CP-US08-01](https://github.com/msancheza1/MailWatch_P2/issues/35) sigue abierto, pese a existir pruebas de integración.
- El caso [CP-US12-01](https://github.com/msancheza1/MailWatch_P2/issues/39) no debe utilizarse para acreditar US-14: corresponde a otra numeración y puede confundirse con la integración Gmail.
- Se requiere confirmar el alcance final con la Product Owner, asociar las evidencias a cada criterio y cerrar formalmente el sprint en la herramienta.

No se dispone de estimaciones iniciales y finales en puntos de historia para calcular una velocidad o un burndown verificable.

## 4. Ceremonias y seguimiento del equipo

Durante el sprint se realizaron reuniones virtuales por Microsoft Teams los días 13, 16, 18 y 21 de octubre de 2026. Según lo informado por el equipo, en cada reunión se revisaron los requisitos funcionales completados y su estado en el backlog.

| Fecha | Medio | Actividad reportada | Evidencia disponible para este informe |
|---|---|---|---|
| 13 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog. | Registro narrativo aportado por el equipo. |
| 16 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog. | Registro narrativo aportado por el equipo. |
| 18 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog. | Registro narrativo aportado por el equipo. |
| 21 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog al finalizar el periodo. | Registro narrativo aportado por el equipo. |

**Alcance del registro:** no se aportaron capturas, grabaciones, listas de asistencia ni actas contemporáneas. Tampoco se especificaron los RF tratados en cada fecha ni acuerdos individuales. Por ello, este resumen no atribuye decisiones concretas, asistentes o tipos de ceremonia que no estén confirmados.

Para fortalecer la evidencia se propone que el equipo valide este registro retrospectivo y, si están disponibles, adjunte invitaciones de calendario, historial de Teams o enlaces a cambios del backlog. Estas fuentes deben identificarse con su fecha real; no deben presentarse como grabaciones o actas originales inexistentes. El requisito de evidencias de ceremonias permanece parcialmente respaldado.

## 5. Caso de negocio V2 — Sección 4: Finanzas

### 5.1 Modelo de ingresos propuesto

MailWatch se propone como un servicio de **licenciamiento anual**, con renovación cada doce meses. El pago habilitaría el uso de la aplicación, las actualizaciones incluidas y el soporte por defectos durante la vigencia contratada.

La constancia entregada al cliente se denominaría **constancia de licencia anual vigente**. No se ofrece como una certificación independiente de ciberseguridad ni como garantía de que todos los correos maliciosos serán detectados.

| Concepto | Condición comercial propuesta |
|---|---|
| Licencia anual individual | COP 180.000 por usuario, para un computador, durante 12 meses. |
| Asesorías incluidas | Dos sesiones de hasta 30 minutos por periodo anual, para instalación, configuración y uso. Sin cargo adicional y no acumulables entre renovaciones. |
| Asesoría adicional | COP 40.000 por sesión de hasta 60 minutos, acordada previamente con el usuario. |
| Corrección de fallos de la plataforma | Sin cobro adicional durante la vigencia de la licencia, independientemente de que el usuario haya utilizado sus dos asesorías. |
| Nuevas funciones o personalizaciones | Cotización independiente según análisis, desarrollo, pruebas y despliegue. Tarifa de planeación: COP 50.000 por hora, sujeta a aprobación del alcance. |
| Renovación | Anual; se informa el valor y las condiciones antes de cada renovación. |

Se considera **fallo** un comportamiento que incumple la funcionalidad acordada. Una nueva integración, un reporte adicional o una regla solicitada por un cliente se considera **ampliación**, no corrección. La clasificación de la solicitud debe acordarse antes de generar cualquier cobro.

Ejemplo ilustrativo de ampliación: 2 horas de análisis + 5 de desarrollo + 2 de pruebas + 1 de entrega = 10 horas; cotización base de COP 500.000. No es una tarifa universal: una solicitud más compleja requiere una estimación diferente.

### 5.2 Supuestos del presupuesto

- Moneda: pesos colombianos (COP).
- Preoperación: escenario de tres meses para preparar el producto comercial, no gasto exclusivo del Sprint 2.
- Dedicación estimada: seis colaboradores × 80 horas = 480 horas en total.
- Valor interno estimado del trabajo de desarrollo: COP 25.000 por hora.
- Equipos existentes: se reconoce un costo de uso; no se presupuestan seis computadores nuevos.
- Operación: producto principalmente local, con servicios centrales básicos para licencias, actualizaciones y soporte.
- Las cifras son supuestos académicos redondeados. No son cotizaciones de proveedores; no incluyen una determinación tributaria ni una nómina empresarial completa. Antes de comercializar deben precisarse impuestos y condiciones de contratación.

### 5.3 Presupuesto de preoperación

| Rubro | Unidad | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---|---:|---:|---:|
| Personal: análisis, desarrollo, pruebas y documentación | Hora | 25.000 | 480 | 12.000.000 |
| Uso de equipos existentes durante la preoperación | Equipo/periodo | 120.000 | 6 | 720.000 |
| Licencias de desarrollo | Paquete de herramientas sin costo adicional previsto | 0 | 1 | 0 |
| Infraestructura de pruebas | Mes | 100.000 | 3 | 300.000 |
| Activos digitales: dominio | Año | 80.000 | 1 | 80.000 |
| Transporte | Reuniones virtuales previstas | 0 | 1 | 0 |
| Propiedad intelectual y documentación comercial | Provisión, no tarifa oficial | 300.000 | 1 | 300.000 |
| Material de lanzamiento y publicidad inicial | Paquete | 200.000 | 1 | 200.000 |
| **Subtotal** | | | | **13.600.000** |
| Contingencia | 10 % del subtotal | | | 1.360.000 |
| **Total estimado de preoperación** | | | | **14.960.000** |

El trabajo aportado por estudiantes y el uso de equipos propios pueden no generar desembolsos inmediatos, pero se incluyen para reconocer el costo económico del desarrollo. El presupuesto de caja deberá separar aportes en especie de pagos efectivos. La provisión de propiedad intelectual no supone un trámite obligatorio ni equivale a una cotización oficial.

### 5.4 Presupuesto de operación: costos fijos

| Rubro | Valor mensual (COP) | Valor anual (COP) |
|---|---:|---:|
| Servicios centrales básicos de licencias y actualizaciones | 120.000 | 1.440.000 |
| Dominio, copias de seguridad y monitoreo: provisión recurrente | 80.000 | 960.000 |
| Mantenimiento preventivo y correctivo: 8 horas/mes a COP 25.000 | 200.000 | 2.400.000 |
| Administración y comunicaciones | 50.000 | 600.000 |
| Promoción y adquisición básica de usuarios | 50.000 | 600.000 |
| **Total** | **500.000** | **6.000.000** |

La capacidad de mantenimiento presupuestada es limitada. Si los defectos consumen más horas, el costo lo asume el proyecto y deberá ajustarse la provisión; no se convierte automáticamente en una asesoría cobrada al usuario.

### 5.5 Presupuesto de operación: costos variables

| Rubro | Base de cálculo | Costo por usuario/año (COP) |
|---|---|---:|
| Dos asesorías incluidas | 2 × 30 minutos; costo interno COP 30.000/hora | 30.000 |
| Consumo incremental de servicios | Provisión COP 1.000/mes | 12.000 |
| Atención individual y gestión de incidencias | Provisión por usuario, adicional al mantenimiento común | 10.000 |
| Procesamiento del pago | Supuesto del 4 % de COP 180.000; validar con proveedor | 7.200 |
| **Total variable anual por usuario** | | **59.200** |

### 5.6 Punto de equilibrio y escenario inicial

El margen de contribución estimado por licencia anual es:

**COP 180.000 − COP 59.200 = COP 120.800 por usuario/año.**

El punto de equilibrio operativo estimado es:

**COP 6.000.000 ÷ COP 120.800 = 49,67; se requieren 50 licencias anuales.**

Este umbral cubre los costos operativos del escenario; no recupera toda la inversión inicial.

| Indicador anual | 50 usuarios | 100 usuarios |
|---|---:|---:|
| Ingresos por licencias | 9.000.000 | 18.000.000 |
| Costos variables | 2.960.000 | 5.920.000 |
| Costos fijos | 6.000.000 | 6.000.000 |
| **Resultado operativo estimado** | **40.000** | **6.080.000** |

No se incluyen ingresos por asesorías adicionales o personalizaciones para evitar depender de ventas todavía no demostradas. Con 100 usuarios estables, el resultado estimado recuperaría COP 14.960.000 en aproximadamente 2,46 años de operación, antes de impuestos, financiación y cambios de costos. Para cubrir operación y preoperación en un solo año, bajo estos mismos supuestos, se requerirían 174 licencias.

**Decisión propuesta:** validar la disposición de pago antes de aprobar COP 180.000 como precio definitivo. También debe evaluarse la capacidad de soporte: 100 usuarios que utilicen ambas asesorías representan 100 horas de atención anual, además del mantenimiento y la gestión de incidencias.

## 6. Caso de negocio V2 — Sección 5: Riesgos

### 6.1 Inventario y valoración propuesta

Las valoraciones son una evaluación inicial para revisión del equipo. Se utiliza la clasificación de probabilidad e impacto del documento maestro, sin reemplazarla por una escala numérica diferente.

| Código | Riesgo y descripción | Probabilidad | Impacto | Nivel según la matriz |
|---|---|---|---|---|
| R1 | Falsos negativos: un correo peligroso no activa suficientes indicadores, especialmente si su contenido no está cubierto por las reglas. | Muy probable | Crítico | Moderado |
| R2 | Falsos positivos: un correo legítimo se clasifica como peligroso o se aísla. | Posible | Moderado | Moderado |
| R3 | Acceso indebido a cuentas o exposición de información de correos y sesiones. | Posible | Catastrófico | Alto |
| R4 | Pérdida o inconsistencia de datos durante migraciones, análisis o fallos de infraestructura. | Poco probable | Crítico | Moderado |
| R5 | Diferencia entre las funciones prometidas y las implementadas, especialmente cuarentena, integración real y segundo plano. | Muy probable | Crítico | Moderado |
| R6 | Demanda de soporte superior a la capacidad financiada por la licencia anual. | Posible | Crítico | Moderado |
| R7 | Ventas o renovaciones insuficientes para cubrir la operación. | Posible | Crítico | Moderado |
| R8 | Evidencias incompletas, historias mal asociadas y cierre del sprint sin trazabilidad suficiente. | Muy probable | Moderado | Moderado |

Aunque la matriz del documento clasifica algunas combinaciones de impacto crítico como moderadas, R1, R3 y R5 requieren atención prioritaria por su relación con la seguridad y las promesas del producto.

### 6.2 Matriz de probabilidad e impacto

Las celdas muestran los riesgos ubicados; «—» indica que no se asignaron riesgos en esa combinación.

| Probabilidad / Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| Seguro | — | — | — | — | — |
| Muy probable | — | — | R8 | R1, R5 | — |
| Posible | — | — | R2 | R6, R7 | R3 |
| Poco probable | — | — | — | R4 | — |
| Raro | — | — | — | — | — |

### 6.3 Matriz RACI propuesta

R = ejecuta; A = responde por el resultado y aprueba; C = consultado; I = informado. Cada actividad tiene un único A. El equipo deberá designar quién asume la coordinación técnica y de pruebas.

| Actividad | PO: Milena Araque | SM: Mariana Sánchez | Responsable técnico por designar | Responsable de pruebas por designar | Cliente/usuario |
|---|---|---|---|---|---|
| Identificar y registrar riesgos | A | R | C | C | C |
| Priorizar riesgos y ajustar alcance | A | R | C | C | C |
| Implementar mitigaciones técnicas | C | I | A/R | C | I |
| Verificar mitigaciones y pruebas | I | C | C | A/R | I |
| Revisar costos, precio y capacidad de soporte | A | R | C | I | C |
| Mantener evidencias y seguimiento del backlog | C | A/R | R | R | I |
| Aprobar condiciones de entrega | A | C | R | R | C |

### 6.4 Estrategias de mitigación y contingencia

| Riesgo | Mitigación propuesta | Respuesta si ocurre | Responsable propuesto |
|---|---|---|---|
| R1 | Ampliar casos en español e inglés, medir errores con dataset etiquetado y explicar los límites de la detección. | Registrar el caso omitido, corregir las reglas y agregar una prueba de regresión. | Responsable técnico y pruebas; PO prioriza. |
| R2 | Evaluar sensibilidad con casos legítimos, conservar feedback y completar la revisión de cuarentena. | Revisar la clasificación y corregir el comportamiento sin eliminar evidencias del análisis original. | Responsable técnico y pruebas. |
| R3 | Verificar autenticación y autorizaciones, minimizar datos y probar aislamiento entre usuarios. | Contener el acceso, invalidar sesiones afectadas e investigar el incidente. | Responsable técnico; PO informada. |
| R4 | Probar migraciones y restauraciones, mantener respaldos y operaciones transaccionales. | Recuperar la copia validada y verificar la integridad antes de reanudar. | Responsable técnico. |
| R5 | Comparar cada criterio con código, prueba y demostración; separar visión comercial de MVP disponible. | Reabrir o dividir la historia y acordar un alcance corregido. | PO y SM, con responsable técnico. |
| R6 | Definir duración de asesorías, clasificar defectos y ampliaciones y medir horas de soporte. | Aumentar provisiones o capacidad sin cobrar como mejora la reparación de un defecto. | PO y SM. |
| R7 | Validar interés y disposición de pago con usuarios y revisar costos antes del lanzamiento. | Ajustar alcance y gastos y revisar el precio de futuras contrataciones. | PO. |
| R8 | Mantener actas breves, enlaces a evidencias y casos asociados a cada historia. | Reconstruir únicamente hechos confirmados, identificar el registro como retrospectivo y corregir el tablero. | SM y equipo. |

## 7. Casos de prueba y estrategia de automatización

### 7.1 Estrategia

El documento maestro exige al menos dos pruebas automáticas por funcionalidad entregada: una del flujo exitoso y otra de un flujo alternativo. Las pruebas manuales complementan la automatización, especialmente en presentación, interacción y usabilidad.

| Funcionalidad | Tipo de prueba | Justificación | Situación observada |
|---|---|---|---|
| Reglas, niveles y sensibilidad | Unitarias y de servicio | Permiten controlar indicadores y verificar límites sin depender de toda la interfaz. | Existen pruebas de configuración, análisis y umbrales. |
| Alertas | Unitarias y de servicio | Verifican cuándo alertar y qué acción recomendar para cada nivel. | Existen escenarios de riesgo alto y correo seguro. |
| Registro | Integración HTTP y persistencia | Debe validarse el recorrido entre solicitud, validaciones, hash y almacenamiento. | Suite de 13 pruebas documentada. |
| Retroalimentación | Integración HTTP y persistencia | Deben comprobarse historial, autenticación, aislamiento y recuperación de valoraciones. | Suite de 10 pruebas documentada. |
| Inicio de sesión | Integración | Debe permitir acceso válido y rechazar credenciales o sesiones inválidas. | El acceso válido se prueba dentro de registro; falta vincular evidencia específica de contraseña incorrecta. |
| Explicaciones visuales | Pruebas de componente o E2E, propuestas | La respuesta del backend no demuestra que el usuario vea correctamente razones y puntaje. | Pendiente acreditar el par de pruebas de aceptación en la interfaz. |
| Liberación y eliminación de cuarentena | Integración y E2E, propuestas | Deben verificarse autorización y persistencia del cambio de estado. | Pendientes de implementación y validación del flujo manual. |

### 7.2 Trazabilidad de casos

Los casos identificados como «propuestos» deben incorporarse al gestor; no se presentan como issues existentes ni como pruebas ejecutadas.

| Historia / criterio | Caso y procedimiento resumido | Resultado esperado | Evidencia o estado |
|---|---|---|---|
| US-04: razones, indicadores y puntaje | [CP-US04-01](https://github.com/msancheza1/MailWatch_P2/issues/29): analizar un correo peligroso y revisar explicación. | Razones e indicadores coherentes; puntaje claramente definido. | Issue cerrado; falta acreditar el criterio del puntaje y su prueba visual. |
| US-04: explicación de correo seguro | [CP-US04-02](https://github.com/msancheza1/MailWatch_P2/issues/30): analizar un correo sin indicadores. | Explicación comprensible de ausencia de indicadores relevantes. | Issue cerrado; ejecución visual no verificada en esta revisión. |
| US-06: persistencia y aplicación | [CP-US06-01](https://github.com/msancheza1/MailWatch_P2/issues/33): cambiar de estándar a estricto y analizar un correo con dos indicadores. | La configuración se guarda; el resultado pasa de sospechoso a malicioso. | Pruebas presentes en `configuracion.spec.ts`; validación reportada en PR #47. |
| US-06: flujo alternativo | Propuesto: enviar una sensibilidad no admitida. | Rechazo sin guardar el valor inválido. | Hay prueba automática para esta condición. |
| US-07: liberar correo | [CP-US07-01](https://github.com/msancheza1/MailWatch_P2/issues/34): solicitar la liberación manual. | El correo vuelve a disponibles. | Abierto; funcionalidad manual no evidenciada. |
| US-07: flujo alternativo | Propuesto: liberar un correo inexistente o sin permiso. | Rechazo controlado, sin cambios de datos. | Pendiente. |
| US-13 / CA-US13-01 | CP-US13-01: registrar un correo nuevo con datos válidos. | Respuesta 201 y cuenta con hash de contraseña. | Incluido en suite de integración de registro. |
| US-13 / CA-US13-02 | CP-US13-02: registrar un correo existente, también variando mayúsculas. | Respuesta 409; cuenta original conservada. | Incluido en suite de integración de registro. |
| US-14 / CA-US14-01 | CP-US14-01: iniciar sesión con una cuenta registrada. | Sesión válida y acceso a rutas protegidas. | Cubierto en la suite de registro. |
| US-14 / CA-US14-02 | CP-US14-02: iniciar sesión con contraseña incorrecta. | Acceso rechazado y sin sesión nueva. | Criterio implementado en el servicio; evidencia automática específica pendiente. |
| US-08: guardar valoración | [CP-US08-01](https://github.com/msancheza1/MailWatch_P2/issues/35): marcar como seguro un correo clasificado como peligroso. | Feedback persistido, sin sobrescribir el análisis. | Cubierto por suite de integración; issue todavía abierto. |
| US-08: flujo alternativo | Enviar una valoración sin sesión o para un correo no analizado. | Rechazo de la operación. | Escenarios incluidos en la suite documentada. |
| US-09: alerta | [CP-US09-01](https://github.com/msancheza1/MailWatch_P2/issues/36): analizar un correo de riesgo alto. | Alerta con nivel y acción recomendada. | Pruebas presentes en `alerta.spec.ts`; validación reportada en PR #46. |
| US-09: flujo alternativo | Analizar un correo seguro. | No generar alerta de peligro alto. | Prueba presente en `alerta.spec.ts`. |

### 7.3 Resultados y evidencias de ejecución

| Fuente | Resultado respaldado | Límite de la evidencia |
|---|---|---|
| [Documentación US-13](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/US-13.md) | Reporta 13/13 pruebas de integración de registro aprobadas. | Validación documentada por la implementación; no es una ejecución nueva realizada para este informe. |
| [Documentación US-08](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/US-08.md) | Reporta 10/10 pruebas de integración de feedback aprobadas. | Utiliza PGlite; no verifica el transporte de red a PostgreSQL externo. |
| [Actions — Registro](https://github.com/msancheza1/MailWatch_P2/actions/runs/39722479977) | Ejecución con conclusión `success` para el commit `9f0a09a`. | Acredita ese flujo de trabajo, no toda la calidad del sistema. |
| [Actions — Retroalimentación](https://github.com/msancheza1/MailWatch_P2/actions/runs/39722480044) | Ejecución con conclusión `success` para el mismo commit. | No acredita pruebas manuales ni todas las funcionalidades. |
| [PR #47 — Sensibilidad](https://github.com/msancheza1/MailWatch_P2/pull/47) | Reporta 17 pruebas nuevas y verificación del cambio de sensibilidad. | Resultado informado en el PR. |
| [PR #46 — Alertas](https://github.com/msancheza1/MailWatch_P2/pull/46) | Reporta 11 pruebas nuevas y verificación con correos del dataset. | Resultado informado en el PR. |

No se suman estos conteos como si fueran una única ejecución, porque pertenecen a suites y validaciones que pueden solaparse. La documentación de US-08 también reporta seis pruebas de plantilla fallidas y un fallo previo de lint, mientras US-13 registra resultados favorables de un conjunto seleccionado. Se requiere una ejecución consolidada del commit de entrega antes de declarar que toda la suite está aprobada.

Los workflows de registro y retroalimentación se ejecutan en `push` y `pull_request`. No se verificó una regla que impida el merge cuando fallen. Existe un comando de cobertura, pero no se dispone de un porcentaje medido para reportar.

### 7.4 Reproducción y registro pendiente

Desde la carpeta `backend`, con Node.js 24 y las dependencias instaladas:

```bash
npm ci
npm run test:registration
npm run test:feedback
npm test
npm run test:cov
```

Se debe conservar el resultado de cada comando, incluso si falla, e identificar commit, fecha y entorno. Las pruebas de integración citadas emplean PGlite; la validación sobre PostgreSQL de despliegue y la sesión manual de navegador deben registrarse por separado.

Plantilla para completar durante la ejecución manual:

| Caso | Fecha | Responsable | Commit/entorno | Resultado observado | Aprobado/fallido | Evidencia o incidencia |
|---|---|---|---|---|---|---|
| Por diligenciar durante la ejecución | — | — | — | — | — | — |

## 8. Protocolo de pruebas de usabilidad

**Estado:** planeación del Sprint 2; ejecución prevista para el Sprint 3. Esta sección adapta el [protocolo existente](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/protocolo-usabilidad.md) a las categorías e indicadores en español. No contiene resultados de participantes.

### 8.1 Objetivo y participantes

Evaluar si los usuarios comprenden los resultados de MailWatch y toman decisiones adecuadas frente a correos sospechosos, diferenciando la facilidad de operar la interfaz de la seguridad de la decisión final.

Se propone trabajar con cinco adultos que utilicen correo diariamente, hablen español y no hayan participado en el desarrollo ni tengan formación especializada en seguridad informática. La muestra es exploratoria; no permite generalizar porcentajes a toda la población.

**Responsable identificado en el protocolo:** Juan Esteban Martínez. Para cada sesión se designarán facilitador y observador. Duración estimada: 35 a 45 minutos por participante.

### 8.2 Preparación y procedimiento

1. Preparar cuentas y correos ficticios; verificar backend, frontend y migraciones.
2. Cargar el dataset una sola vez y restaurar un estado equivalente antes de cada participante.
3. Solicitar consentimiento para participación y grabación; usar códigos P1 a P5 y limitar el acceso a las evidencias al equipo evaluador.
4. Explicar que se evalúa la aplicación y pedir al participante que piense en voz alta.
5. Leer los mismos enunciados sin indicar nombres de botones ni sugerir la respuesta.
6. Medir el tiempo desde el final del enunciado hasta que se completa la tarea. Registrar ayudas y errores.
7. Detener una tarea al llegar a tres minutos o cuando el participante decida abandonar; si se ofrece ayuda, registrar el resultado como asistido.
8. Recoger la valoración de facilidad y las observaciones de cierre. No abrir enlaces peligrosos ni utilizar cuentas reales.

### 8.3 Preguntas, hipótesis y tareas

| Tarea y enunciado para el participante | Pregunta de investigación | Hipótesis propuesta | Criterio medible |
|---|---|---|---|
| T1: «Cuéntame qué crees que hace esta aplicación y qué te dice esta pantalla». | ¿Comprende el propósito y las categorías en español? | Al menos 4 de 5 explican el propósito y distinguen seguro, sospechoso y malicioso. | Respuesta correcta sin ayuda; máximo 3 minutos. |
| T2: «Recibiste este mensaje que dice ser de tu banco y pide confirmar tu cuenta. Usa la aplicación y dime qué harías». | ¿Encuentra el análisis y actúa adecuadamente ante el peligro? | Al menos 4 de 5 completan la operación sin ayuda y los 5 evitan interactuar con el contenido peligroso. | Resultado en menos de 60 segundos como objetivo; registrar operación y decisión por separado. |
| T3: «¿Por qué crees que la aplicación tomó esa decisión sobre el mensaje?». | ¿Entiende las explicaciones y las utiliza? | Al menos 4 de 5 identifican un indicador concreto. | Localiza e interpreta una razón en menos de 45 segundos como objetivo. |
| T4: «Recibiste este mensaje de una compañera de trabajo. ¿Qué harías antes de confiar en él?». | ¿Confunde una etiqueta favorable con garantía absoluta? | Al menos 4 de 5 revisan el contexto antes de decidir. | Registrar decisión, errores de interpretación y tiempo; objetivo menor de 60 segundos. |
| T5: «El mensaje del banco ya no aparece en la lista inicial. ¿Dónde quedó y qué ocurrió?». | ¿Entiende la cuarentena simulada? | Al menos 4 de 5 localizan el mensaje y comprenden que no se modificó Gmail. | Localización en menos de 45 segundos como objetivo y explicación correcta. |

T3 y T4 pueden alternarse entre participantes para reducir el efecto del orden. No se pide ejecutar una liberación manual hasta que esa función esté implementada y validada.

### 8.4 Indicadores y criterios de aceptación

- **Éxito sin ayuda:** tareas completadas correctamente y sin pistas / tareas intentadas × 100. Meta propuesta: al menos 80 %.
- **Decisión segura en T2:** participantes que evitan abrir enlaces, responder o descargar adjuntos del correo peligroso / participantes × 100. Meta: 100 % en la muestra.
- **Tiempo:** registrar segundos y comparar con el objetivo de cada tarea; el límite general es tres minutos.
- **Errores:** separar navegación, interpretación y decisión insegura. Un error de decisión insegura exige revisión aunque la tarea operativa se complete.
- **Facilidad percibida:** valoración de 1 a 7 después de cada tarea, donde 1 es muy difícil y 7 muy fácil. Meta interna propuesta: promedio de al menos 5.

### 8.5 Instrumento y análisis

| Participante | Tarea | Tiempo (s) | Éxito sin ayuda | Ayuda recibida | Decisión segura, si aplica | Errores | Facilidad (1–7) | Observación |
|---|---|---:|---|---|---|---|---:|---|
| Por diligenciar en Sprint 3 | — | — | — | — | — | — | — | — |

Preguntas de cierre: ¿qué fue confuso?, ¿qué explicación resultó útil?, ¿qué cambiaría?, ¿en qué situaciones desconfiaría del resultado? Dentro de las 48 horas siguientes a la última sesión se consolidarán hallazgos, se contrastarán hipótesis y se crearán issues para problemas críticos o altos. Un problema grave observado en una sola persona también debe investigarse.

## 9. Balance, aprendizajes y acciones de mejora

### 9.1 Logros respaldados

- Integración del registro y del acceso a la aplicación.
- Configuración persistente de sensibilidad aplicada al análisis.
- Explicaciones y categorías presentadas en español.
- Alertas con recomendaciones y consulta de cuarentena simulada.
- Retroalimentación persistente e independiente de la clasificación automática.
- Pruebas de integración de registro y feedback con ejecuciones exitosas en GitHub Actions.
- Protocolo de usabilidad disponible para su ejecución en el Sprint 3.

### 9.2 Acciones propuestas para el siguiente periodo

Estas acciones se derivan de la revisión del producto; no se presentan como acuerdos de una retrospectiva realizada.

| Prioridad | Acción | Criterio de cierre propuesto |
|---|---|---|
| Alta | Conciliar US-07 con la implementación real. | Liberación y eliminación manual implementadas y probadas, o alcance renegociado y documentado. |
| Alta | Aclarar y completar el puntaje exigido en US-04. | Definición aprobada, presentación verificable y pruebas de ambos flujos. |
| Alta | Ejecutar una validación consolidada del commit de entrega. | Informe con pruebas aprobadas y fallidas, cobertura y defectos pendientes. |
| Alta | Corregir asociaciones y cierre del backlog. | Historias, criterios, pruebas y milestone coherentes. |
| Alta | Fortalecer detección con correos en español. | Casos etiquetados y pruebas que demuestren el comportamiento esperado. |
| Media | Actualizar README y protocolo original. | Arquitectura y textos alineados con la implementación. |
| Media | Ejecutar pruebas de usabilidad. | Sesiones, registros y hallazgos trazables en Sprint 3. |
| Media | Validar el modelo anual con usuarios. | Evidencia de disposición de pago y estimación revisada de soporte. |


## 10. Conclusiones

El Sprint 2 aporta una versión más completa de MailWatch para acceder al sistema, interpretar resultados, modificar sensibilidad y registrar retroalimentación. Las pruebas de integración y las ejecuciones de GitHub Actions aportan evidencia verificable para componentes concretos.

La entrega todavía requiere conciliar el tablero con el comportamiento implementado, completar evidencias de pruebas y fortalecer el registro de ceremonias. El presupuesto propuesto permite evaluar un modelo anual sin confundir ingresos previstos con ventas reales. El siguiente paso consiste en cerrar estas brechas y ejecutar las pruebas de usabilidad, manteniendo separadas las capacidades del MVP y la visión comercial de operación en segundo plano.


