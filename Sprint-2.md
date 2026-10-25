# Informe del Sprint 2 — MailWatch

## 1. Información general

| Campo | Información |
|---|---|
| Proyecto | MailWatch — Proyecto Integrador 2 |
| Entrega | Sprint 2 — MVP versión 2 |
| Periodo | Del 9 al 21 de octubre de 2026 |
| Product Owner | Milena Araque |

Este informe presenta el alcance, los avances, la gestión del trabajo, la segunda versión del caso de negocio, los casos de prueba, la estrategia de automatización y el protocolo de usabilidad de MailWatch. Su estructura responde al documento maestro: caso de negocio, pruebas automáticas, protocolo de usabilidad, desarrollo del MVP V2 y presentación.

## 2. Resumen ejecutivo y objetivo del sprint

El Sprint 2 se orientó a mejorar la interacción del usuario con los resultados del análisis de correos, incorporar la configuración de sensibilidad y fortalecer el acceso mediante registro e inicio de sesión. El trabajo incluyó también dos historias del Sprint 3: retroalimentación sobre clasificaciones y notificación de correos peligrosos. En total se registran siete historias terminadas administrativamente: cinco etiquetadas como Sprint 2 y dos como Sprint 3.

**Objetivo del sprint:** consolidar una segunda versión de MailWatch que permita acceder al sistema, analizar correos de prueba, comprender los indicadores detectados y ajustar el nivel de protección, conservando información para revisar resultados y reportar clasificaciones incorrectas.

La entrega contiene avances funcionales y evidencia automática especialmente sólida en registro, autenticación y retroalimentación. El balance también identifica limitaciones en la administración manual de cuarentena, la acreditación del puntaje de riesgo y la correspondencia entre historias cerradas y casos de prueba. 

### 2.1 Visión del producto y alcance actual

La visión comercial de MailWatch es ofrecer una aplicación instalada en el computador que funcione en segundo plano y ayude a administrar y analizar el correo mediante una licencia anual. El modelo incorpora acompañamiento al usuario, actualizaciones y corrección de fallos de la plataforma.

El MVP de esta entrega trabaja con un dataset y una cuarentena simulada. La integración con correo real y la operación de escritorio en segundo plano pertenecen a la evolución del producto; no se acreditan como capacidades completas de este sprint.

## 3. Alcance, desarrollo y backlog

### 3.1 Historias terminadas del Sprint 2

| Historia | Responsable en GitHub | Estado del issue consultado | Balance funcional |
|---|---|---|---|
| [US-04 — Explicación de la clasificación](https://github.com/msancheza1/MailWatch_P2/issues/6) | hyanesd | Cerrado | La interfaz muestra categorías, razones e indicadores en español y el conteo de indicadores. No se acredita un puntaje de riesgo separado y definido conforme al criterio de la historia. |
| [US-06 — Configuración de sensibilidad](https://github.com/msancheza1/MailWatch_P2/issues/8) | JuanMartinez1906 | Cerrado | Se guarda el modo estándar o estricto y se aplica al análisis. Hay pruebas del cambio de clasificación y del rechazo de valores inválidos. La configuración implementada es global. |
| [US-07 — Administración de cuarentena](https://github.com/msancheza1/MailWatch_P2/issues/9) | hyanesd | Cerrado | Se evidencia consulta de correos aislados y sus motivos. La liberación y eliminación manual no están acreditadas en el controlador y la interfaz revisados. Cumplimiento parcial. |
| [US-13 — Registro de usuario](https://github.com/msancheza1/MailWatch_P2/issues/40) | josemisanfer | Cerrado | Registro con validaciones, normalización del correo, rechazo de duplicados y contraseñas almacenadas mediante hash con sal. Validado mediante integración. |
| [US-14 — Inicio de sesión](https://github.com/msancheza1/MailWatch_P2/issues/42) | OsoRr10 | Cerrado | Inicio de sesión, acceso protegido y cierre de sesión. La suite de registro verifica tanto acceso correcto como rechazo de una contraseña incorrecta. |

### 3.2 Historias terminadas del Sprint 3 e incorporadas en la entrega

Además de las historias de Sprint 2, el equipo trabajó e integró las siguientes historias de Sprint 3. 

| Historia | Responsable asignado en GitHub | Estado verificado | Resultado incorporado | Evidencia |
|---|---|---|---|---|
| [US-08 — Reportar falsos positivos y negativos](https://github.com/msancheza1/MailWatch_P2/issues/10) | josemisanfer | Cerrado, `completed`; etiqueta `sprint-3` | Permite marcar correos como seguros o peligrosos, guardar la valoración, conservar el análisis original y mantener historial por usuario. | [PR #49](https://github.com/msancheza1/MailWatch_P2/pull/49), [documentación US-08](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/US-08.md) y [ejecución de integración](https://github.com/msancheza1/MailWatch_P2/actions/runs/39722480044). |
| [US-09 — Notificación de correo peligroso](https://github.com/msancheza1/MailWatch_P2/issues/11) | JuanMartinez1906 | Cerrado, `completed`; etiqueta `sprint-3` | Genera una alerta ante riesgo alto, muestra el nivel de riesgo e indica una acción recomendada al usuario. | [PR #46](https://github.com/msancheza1/MailWatch_P2/pull/46) y [pruebas de alertas](https://github.com/msancheza1/MailWatch_P2/blob/main/backend/src/analysis/alerta.spec.ts). |

Como mejoras transversales, la interfaz incluye búsqueda, filtros, paginación, categorías en español y mensajes de operación. Estas mejoras acompañan las historias registradas; no se contabilizan como historias adicionales sin un identificador propio. Su presencia tampoco equivale a una evaluación de usabilidad ejecutada.

La retroalimentación se almacena separada del análisis automático. Marcar un correo como seguro no libera automáticamente la cuarentena, no cambia las reglas y no implica reentrenamiento del sistema.

### 3.3 Implementación técnica

La implementación revisada utiliza React, TypeScript y Vite en el frontend; NestJS y TypeScript en el backend; y PostgreSQL para persistencia. Se incluyen migraciones para correos, resultados de análisis, cuarentena, autenticación, configuración y retroalimentación.

El motor combina indicadores de palabras, dominio y enlaces. En modo estándar, tres o más indicadores producen riesgo alto; en modo estricto, ese umbral baja a dos. La configuración modifica el comportamiento sobre el mismo correo, pero el conteo de indicadores no representa una probabilidad estadística de phishing.

Las contraseñas se protegen con hash y sal aleatoria. La retroalimentación toma la identidad de la sesión autenticada y conserva el análisis original. El almacenamiento de análisis y aislamiento utiliza una transacción para mantener la consistencia de la operación.

**Evidencias:** [backend](https://github.com/msancheza1/MailWatch_P2/tree/main/backend), [frontend](https://github.com/msancheza1/MailWatch_P2/tree/main/frontend), [migraciones](https://github.com/msancheza1/MailWatch_P2/tree/main/database/migrations) y [commit de la entrega](https://github.com/msancheza1/MailWatch_P2/commit/9f0a09a0252bee84afa0652598b510881bc03e8a).

### 3.4 Gestión del backlog y balance de cierre

Las cinco historias identificadas con la etiqueta `sprint-2` y las dos identificadas con `sprint-3` figuran cerradas con motivo `completed`. El registro consolidado de las historias reportadas en Done es:

| Sprint de planificación | Historias terminadas registradas | Cantidad |
|---|---|---:|
| Sprint 2 | US-04, US-06, US-07, US-13 y US-14 | 5 |
| Sprint 3 | US-08 y US-09 | 2 |
| **Total de historias registradas** | **Cinco del Sprint 2 y dos del Sprint 3** | **7** |

El total describe el estado administrativo y no representa un 100 % de cumplimiento funcional ni el cierre completo del Sprint 3. Las verificaciones y limitaciones de cada historia se conservan en las secciones técnicas y de pruebas.


### 3.5 Participación colectiva del equipo

Todos los integrantes participaron en el trabajo de la entrega, incluyendo el desarrollo de las historias del Sprint 2 y el avance de las historias US-08 y US-09 del Sprint 3, según la información suministrada por el equipo. El resultado se presenta como un esfuerzo colectivo; las asignaciones individuales de GitHub identifican responsables de seguimiento y no excluyen la colaboración de otros integrantes.

La Product Owner, Milena Araque, y la Scrum Master, Mariana Sánchez, se mantienen identificadas en los roles del proyecto. No se atribuyen horas, porcentajes de contribución ni tareas individuales adicionales que no estén documentadas.

Las historias adelantadas del Sprint 3 amplían el valor de la entrega: US-08 permite registrar la valoración del usuario sobre las clasificaciones, mientras US-09 comunica el riesgo y orienta la acción. Ambas se integran al flujo de análisis y revisión del MVP y cuentan con las evidencias indicadas en este informe.

## 4. Ceremonias y seguimiento del equipo

Durante el sprint se realizaron reuniones virtuales por Microsoft Teams los días 13, 16, 18 y 21 de octubre de 2026. En cada reunión se revisaron los requisitos funcionales completados y su estado en el backlog, según el registro narrativo del equipo.

| Fecha | Medio | Actividad reportada | Soporte documental |
|---|---|---|---|
| 13 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog. | Registro narrativo retrospectivo del equipo. |
| 16 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog. | Registro narrativo retrospectivo del equipo. |
| 18 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog. | Registro narrativo retrospectivo del equipo. |
| 21 de octubre de 2026 | Microsoft Teams | Seguimiento de los RF completados y revisión del backlog al finalizar el periodo. | Registro narrativo retrospectivo del equipo. |

Estas reuniones permitieron mantener el seguimiento del trabajo y discutir el avance de los requisitos funcionales. No se dispone de capturas, grabaciones, listas de asistencia ni actas contemporáneas en las fuentes suministradas. El informe conserva las fechas, el medio y el tema confirmado, sin atribuir asistentes, acuerdos específicos o ceremonias formales no documentadas. El soporte disponible es narrativo y no sustituye evidencia audiovisual o actas originales.

## 5. Caso de negocio V2 — Sección 4: Finanzas

### 5.1 Modelo de ingresos

MailWatch plantea un modelo de **licenciamiento anual de COP 380.000 por usuario y un computador**, con vigencia de doce meses. El pago incluye el uso de la versión comercial, sus actualizaciones contempladas y el soporte por defectos durante el periodo contratado.

La constancia entregada al cliente se denomina **constancia de licencia anual vigente**. No se ofrece como certificación independiente de ciberseguridad ni como garantía de detección de todos los correos maliciosos.

| Concepto | Condición del modelo comercial |
|---|---|
| Licencia anual individual | COP 380.000 por usuario y un computador, durante 12 meses. |
| Asesorías incluidas | Dos sesiones de hasta 30 minutos por periodo anual, para instalación, configuración y uso. Sin cargo adicional y no acumulables entre renovaciones. |
| Asesoría adicional | COP 40.000 por sesión de hasta 60 minutos, acordada previamente con el usuario. |
| Corrección de fallos de la plataforma | Sin cobro adicional durante la vigencia de la licencia, independientemente del uso de las dos asesorías. |
| Nuevas funciones o personalizaciones | Cotización independiente según análisis, desarrollo, pruebas y despliegue. Referencia de estimación: COP 50.000 por hora. |
| Renovación | Anual, con comunicación previa del valor y las condiciones de la nueva vigencia. |

Un **fallo** es un comportamiento que incumple la funcionalidad acordada. Una **ampliación** incorpora una capacidad nueva, como otra integración, un reporte adicional o una regla específica solicitada por el cliente. La clasificación de la solicitud y su alcance se comunican antes de cualquier cobro. La corrección de un defecto no consume las asesorías incluidas ni se transforma en una personalización facturable.

### 5.2 Supuestos del presupuesto

- Moneda: pesos colombianos (COP).
- Preoperación: tres meses para preparar el producto comercial; no corresponde exclusivamente al costo del Sprint 2.
- Dedicación de desarrollo: seis colaboradores × 80 horas = 480 horas.
- Valor interno del trabajo de desarrollo: COP 25.000 por hora.
- Equipos existentes: se reconoce su uso, sin presupuestar seis computadores nuevos.
- Operación: aplicación principalmente local con servicios centrales básicos de licencias, actualizaciones y soporte.
- Costos fijos operativos: COP 500.000 mensuales, equivalentes a COP 6.000.000 anuales.
- Comisión de procesamiento del pago: supuesto de planeación del 4 % de la licencia, no cotización de un proveedor.

Las cifras son estimaciones académicas redondeadas.

### 5.3 Presupuesto de preoperación

| Rubro | Unidad | Costo unitario (COP) | Cantidad | Subtotal (COP) |
|---|---|---:|---:|---:|
| Personal: análisis, desarrollo, pruebas y documentación | Hora | 25.000 | 480 | 12.000.000 |
| Uso de equipos existentes durante la preoperación | Equipo/periodo | 120.000 | 6 | 720.000 |
| Licencias de desarrollo | Herramientas sin costo adicional previsto | 0 | 1 | 0 |
| Infraestructura de pruebas | Mes | 100.000 | 3 | 300.000 |
| Activos digitales: dominio | Año | 80.000 | 1 | 80.000 |
| Transporte | Reuniones virtuales previstas | 0 | 1 | 0 |
| Propiedad intelectual y documentación comercial | Provisión, no tarifa oficial | 300.000 | 1 | 300.000 |
| Material de lanzamiento y publicidad inicial | Paquete | 200.000 | 1 | 200.000 |
| **Subtotal** | | | | **13.600.000** |
| Contingencia | 10 % del subtotal | | | 1.360.000 |
| **Total estimado de preoperación** | | | | **14.960.000** |

### 5.4 Presupuesto de operación: costos fijos

| Rubro | Valor mensual (COP) | Valor anual (COP) |
|---|---:|---:|
| Servicios centrales básicos de licencias y actualizaciones | 120.000 | 1.440.000 |
| Dominio, copias de seguridad y monitoreo: provisión recurrente | 80.000 | 960.000 |
| Mantenimiento preventivo y correctivo: 8 horas/mes a COP 25.000 | 200.000 | 2.400.000 |
| Administración y comunicaciones | 50.000 | 600.000 |
| Promoción y adquisición básica de usuarios | 50.000 | 600.000 |
| **Total** | **500.000** | **6.000.000** |

La provisión de mantenimiento financia correcciones comunes de la plataforma. Si los defectos demandan más horas, el sobrecosto afecta al proyecto; no se traslada automáticamente al usuario como asesoría o mejora adicional.

### 5.5 Presupuesto de operación: costos variables

| Rubro | Base de cálculo | Costo por usuario/año (COP) |
|---|---|---:|
| Dos asesorías incluidas | 2 × 30 minutos; costo interno COP 30.000/hora | 30.000 |
| Consumo incremental de servicios | Provisión COP 1.000/mes | 12.000 |
| Atención individual y gestión de incidencias | Provisión por usuario, adicional al mantenimiento común | 10.000 |
| Procesamiento del pago | 4 % de COP 380.000 | 15.200 |
| **Total variable anual por usuario** | | **67.200** |

Las asesorías incluidas se presupuestan suponiendo que todos los clientes utilizan las dos sesiones. La atención individual contempla recepción y seguimiento de incidencias, mientras el mantenimiento fijo cubre las correcciones compartidas del producto.

### 5.6 Punto de equilibrio y escenario inicial

Con una licencia de **COP 380.000 por usuario al año**, el margen de contribución estimado es:

**COP 380.000 − COP 67.200 = COP 312.800 por usuario/año.**

El punto de equilibrio operativo estimado es:

**COP 6.000.000 ÷ COP 312.800 = 19,18; se requieren 20 licencias anuales.**

Este umbral cubre los costos operativos del escenario, pero no recupera toda la inversión inicial.

| Indicador anual | 50 usuarios | 100 usuarios |
|---|---:|---:|
| Ingresos por licencias | COP 19.000.000 | COP 38.000.000 |
| Costos variables | COP 3.360.000 | COP 6.720.000 |
| Costos fijos | COP 6.000.000 | COP 6.000.000 |
| **Resultado operativo estimado** | **COP 9.640.000** | **COP 25.280.000** |

No se incluyen ingresos por asesorías adicionales o personalizaciones, para evitar depender de ventas todavía no demostradas.

Con **100 usuarios estables**, el resultado anual estimado permitiría recuperar la inversión inicial de **COP 14.960.000** en aproximadamente **0,59 años de operación, equivalentes a 7,1 meses**, si el resultado se distribuyera uniformemente durante el año. Este cálculo no contempla impuestos, financiación, tiempo de adquisición de clientes ni variaciones de costos; tampoco representa el calendario efectivo de cobros y desembolsos de licencias anuales.

Para cubrir la operación anual y la inversión inicial durante el primer año:

**(COP 6.000.000 + COP 14.960.000) ÷ COP 312.800 = 67,01; se requieren 68 licencias anuales.**

El precio de COP 380.000 se adopta como supuesto del modelo comercial de este informe. Su aceptación por el mercado no se considera demostrada. La capacidad de soporte también condiciona el escenario: 100 clientes que utilicen ambas asesorías representan 100 horas de atención anual, adicionales al mantenimiento y la gestión de incidencias.

## 6. Caso de negocio V2 — Sección 5: Riesgos

### 6.1 Inventario y valoración

La valoración utiliza las categorías de probabilidad e impacto del documento maestro. Corresponde al análisis de riesgos del caso de negocio y no a frecuencias medidas de incidentes.

| Código | Riesgo y descripción | Probabilidad | Impacto | Nivel según la matriz |
|---|---|---|---|---|
| R1 | Falsos negativos: un correo peligroso no activa suficientes indicadores, especialmente cuando el contenido no está cubierto por las reglas. | Muy probable | Crítico | Moderado |
| R2 | Falsos positivos: un correo legítimo se clasifica como peligroso o se aísla. | Posible | Moderado | Moderado |
| R3 | Acceso indebido o exposición de información de correos y sesiones. | Posible | Catastrófico | Alto |
| R4 | Pérdida o inconsistencia de datos durante migraciones, análisis o fallos de infraestructura. | Poco probable | Crítico | Moderado |
| R5 | Diferencia entre las funciones ofrecidas y las implementadas: cuarentena manual, correo real y segundo plano. | Muy probable | Crítico | Moderado |
| R6 | Demanda de soporte y reparación superior a la capacidad financiada por la licencia. | Posible | Crítico | Moderado |
| R7 | Ventas o renovaciones insuficientes al precio anual de COP 380.000. | Posible | Crítico | Moderado |
| R8 | Evidencias incompletas y diferencias entre historias, pruebas y estado de cierre. | Muy probable | Moderado | Moderado |

Aunque la matriz del documento maestro clasifica algunas combinaciones de impacto crítico como moderadas, R1, R3 y R5 reciben prioridad de atención por su relación con la seguridad y las capacidades ofrecidas.

### 6.2 Matriz de probabilidad e impacto

| Probabilidad / Impacto | Despreciable | Marginal | Moderado | Crítico | Catastrófico |
|---|---|---|---|---|---|
| Seguro | — | — | — | — | — |
| Muy probable | — | — | R8 | R1, R5 | — |
| Posible | — | — | R2 | R6, R7 | R3 |
| Poco probable | — | — | — | R4 | — |
| Raro | — | — | — | — | — |

### 6.3 Matriz RACI de gestión de riesgos

R = ejecuta; A = responde por el resultado; C = consultado; I = informado. La siguiente distribución es el esquema de gestión definido para este informe, sin atribuir cargos técnicos individuales no documentados. Desarrollo y pruebas se representan como funciones del equipo. Cada actividad tiene un único A.

| Actividad | PO: Milena Araque | SM: Mariana Sánchez | Equipo de desarrollo | Función de pruebas del equipo | Cliente/usuario |
|---|---|---|---|---|---|
| Identificar y registrar riesgos | A | R | C | C | C |
| Priorizar riesgos y ajustar alcance | A | R | C | C | C |
| Coordinar e implementar mitigaciones técnicas | C | A | R | C | I |
| Consolidar la verificación de mitigaciones | I | A | C | R | I |
| Revisar costos, precio y capacidad de soporte | A | R | C | I | C |
| Mantener evidencias y trazabilidad del backlog | C | A | R | R | I |
| Evaluar las condiciones de aceptación de la entrega | A | C | R | R | C |

### 6.4 Estrategias de mitigación y contingencia

| Riesgo | Mitigación | Respuesta ante materialización | Responsabilidad según RACI |
|---|---|---|---|
| R1 | Ampliar casos en español e inglés, evaluar un dataset etiquetado y comunicar los límites de la detección. | Registrar el correo omitido, ajustar reglas e incorporar regresión. | Desarrollo y pruebas; PO prioriza. |
| R2 | Evaluar sensibilidad con correos legítimos, conservar feedback y completar revisión de cuarentena. | Investigar la clasificación sin borrar el análisis original. | Desarrollo y pruebas; SM coordina. |
| R3 | Verificar autorizaciones, minimizar datos y probar aislamiento por usuario. | Contener el acceso, invalidar sesiones afectadas e investigar el incidente. | Desarrollo; SM coordina y PO informada. |
| R4 | Probar migraciones y restauración, usar respaldos y operaciones transaccionales. | Recuperar datos y comprobar integridad antes de reanudar. | Desarrollo y pruebas. |
| R5 | Comparar criterios con implementación, pruebas y demostraciones; separar MVP y visión comercial. | Registrar la brecha y ajustar el alcance de la entrega. | PO y SM, con desarrollo. |
| R6 | Definir duración de asesorías y medir horas de soporte y corrección. | Ajustar capacidad y provisiones sin facturar como mejora la reparación de un defecto. | PO y SM. |
| R7 | Evaluar disposición de pago, adquisición y renovación antes de ampliar gastos. | Ajustar costos, alcance comercial y futuras ofertas. | PO. |
| R8 | Mantener registros de reuniones y relaciones entre criterio, prueba y evidencia. | Identificar los registros retrospectivos y conservar las discrepancias en el informe de cierre. | SM y equipo. |

## 7. Casos de prueba y estrategia de automatización

### 7.1 Estrategia

La estrategia combina pruebas unitarias y de servicio para las reglas de análisis con pruebas de integración para autenticación, registro y retroalimentación. La interacción visual y la usabilidad constituyen una dimensión adicional que no queda demostrada por una respuesta correcta de la API.

| Funcionalidad | Tipo de prueba | Justificación | Cobertura identificada |
|---|---|---|---|
| Análisis y clasificación | Unitarias/de servicio e integración | Permiten controlar entradas y verificar categoría, indicadores y persistencia. | Casos de correos maliciosos, seguros, sospechosos y correos inexistentes. |
| Sensibilidad | Unitarias y de servicio | Verifican límites, persistencia y efecto sobre el resultado. | Estándar, estricto y rechazo de configuración inválida. |
| Alertas | Unitarias y de servicio | Verifican cuándo alertar y qué acción recomendar. | Riesgo alto y ausencia de alerta de alto riesgo para correo seguro. |
| Cuarentena automática | Unitarias/de servicio e integración | Verifican aislamiento, conservación de motivos y consistencia. | Aislamiento de riesgo alto y disponibilidad de riesgo bajo/medio. No equivale a liberación manual. |
| Registro y autenticación | Integración HTTP, hash y SQL | Verifican el recorrido completo entre solicitud, validación, credenciales y almacenamiento. | Registro exitoso, duplicados, acceso correcto, contraseña incorrecta, rutas protegidas y logout. |
| Retroalimentación | Integración HTTP y SQL | Verifica historial, identidad, persistencia y rechazo de operaciones inválidas. | Falsos positivos/negativos, confirmaciones, reintentos y errores de almacenamiento. |
| Explicaciones visuales y administración manual de cuarentena | Verificación funcional de interfaz/E2E | Permitirían acreditar la presentación completa y las acciones del usuario. | No se acredita una ejecución de aceptación completa para estas funciones. |

El documento maestro exige un flujo exitoso y otro alternativo automatizados por funcionalidad entregada. La evidencia respalda esos tipos de escenarios en registro, autenticación, feedback, sensibilidad, alertas y cuarentena automática. No se declara cumplimiento integral de ese requisito para la explicación visual ni para la administración manual de cuarentena.

### 7.2 Criterio para interpretar los resultados

Se distinguen tres tipos de evidencia:

1. **Ejecución automática satisfactoria:** existe una suite y un workflow exitoso que respalda su ejecución.
2. **Resultado reportado por la implementación:** el PR o documento técnico registra la validación realizada, sin constituir una ejecución nueva de este informe.
3. **Estado del backlog o revisión estática:** acredita el estado del issue o la presencia de código, pero no demuestra por sí solo una prueba ejecutada.


### 7.3 Casos de prueba del Sprint 2 y resultados respaldados

| Caso e historia | Entrada o procedimiento | Resultado esperado | Resultado documentado y estado de validación |
|---|---|---|---|
| [CP-US04-01](https://github.com/msancheza1/MailWatch_P2/issues/29): explicación de correo malicioso | Analizar correo clasificado como Malicious. | Mostrar puntaje, razones e indicadores. | Issue cerrado. El código presenta razones, indicadores y su conteo. No hay evidencia suficiente para aprobar el criterio completo del puntaje ni una ejecución visual integral. |
| [CP-US04-02](https://github.com/msancheza1/MailWatch_P2/issues/30): explicación de correo seguro | Analizar correo sin indicadores relevantes. | Explicar la clasificación segura. | Issue cerrado. La API clasifica casos seguros en pruebas; la aceptación de su explicación visual no está documentada por una ejecución específica. |
| [CP-US06-01](https://github.com/msancheza1/MailWatch_P2/issues/33): cambiar sensibilidad | Analizar el mismo correo con dos indicadores en estándar y estricto. | Guardar configuración y aplicar nuevos umbrales. | El PR #47 reporta que el correo #5 pasa de Suspicious/disponible a Malicious/cuarentena/alerta. Caso cerrado y pruebas de servicio presentes. |
| US-06: alternativa de configuración inválida | Enviar un valor distinto de estándar o estricto. | Rechazar el valor. | Existe prueba de rechazo en `configuracion.spec.ts`; el PR #47 reporta 17 pruebas nuevas. |
| [CP-US07-01](https://github.com/msancheza1/MailWatch_P2/issues/34): liberar correo | Solicitar liberación manual de cuarentena. | El correo vuelve al estado disponible. | Caso abierto. No se acredita operación manual implementada ni resultado de ejecución. No se contabiliza como aprobado. |
| CP-US13-01 / CA-US13-01: registro válido | Enviar correo nuevo y contraseña válida. | Respuesta 201 y cuenta creada. | La suite verifica una cuenta persistida, hash distinto de la contraseña, verificación correcta del hash y ausencia de sesión automática. Ejecución satisfactoria. |
| CP-US13-02 / CA-US13-02: correo duplicado | Intentar registrar un correo existente con otra contraseña. | Respuesta 409 y cuenta original intacta. | La suite verifica rechazo, conservación exacta de la cuenta y acceso con la contraseña original. Ejecución satisfactoria. |
| CP-US14-01 / CA-US14-01: login correcto | Iniciar sesión con la cuenta creada. | Acceso al sistema y sesión válida. | Se verifica respuesta 200, token, identidad autenticada y acceso a correos. Ejecución satisfactoria dentro de la suite de registro. |
| CP-US14-02 / CA-US14-02: contraseña incorrecta | Tras rechazar el registro duplicado, intentar login con la contraseña distinta. | Rechazar el acceso. | La suite de registro exige y obtiene 401 en este escenario. El caso está cubierto aunque su comprobación forme parte de la prueba de duplicados. |
| [CP-US08-01](https://github.com/msancheza1/MailWatch_P2/issues/35): falso positivo | Marcar como seguro un correo analizado como malicioso. | Guardar retroalimentación. | La suite verifica respuesta 201, tipo `false_positive`, riesgo original HIGH, identidad, fecha y persistencia. El análisis y la cuarentena se conservan. Ejecución satisfactoria; issue aún abierto. |
| US-08: falso negativo | Marcar como peligroso un correo analizado como seguro. | Guardar reporte vinculado al análisis original. | La suite verifica `false_negative`, riesgo original LOW y conservación de la clasificación automática original. Ejecución satisfactoria. |
| [CP-US09-01](https://github.com/msancheza1/MailWatch_P2/issues/36): riesgo alto | Analizar correo peligroso. | Generar aviso con nivel y recomendación. | PR #46 reporta alerta y cuarentena para los correos #1, #3 y #4. Caso cerrado y pruebas de alerta presentes. |
| US-09: correo seguro | Analizar correo sin indicadores de peligro. | No generar alerta de riesgo alto. | PR #46 reporta que el correo #2 permanece disponible y no activa esa alerta; existe prueba del escenario. |

Los identificadores CP-US13 y CP-US14 aparecen en sus historias [US-13](https://github.com/msancheza1/MailWatch_P2/issues/40) y [US-14](https://github.com/msancheza1/MailWatch_P2/issues/42); no se presentan como issues independientes.

### 7.4 Regresión y otros casos del backlog

| Casos | Propósito | Balance de evidencia |
|---|---|---|
| [CP-US01-01](https://github.com/msancheza1/MailWatch_P2/issues/19) y [CP-US01-02](https://github.com/msancheza1/MailWatch_P2/issues/24) | Carga correcta y rechazo de dataset inválido. | Cerrados en backlog. Los textos contienen resultados esperados; no se aportan registros individuales de ejecución suficientes para reconstruir su resultado. |
| [CP-US02-01](https://github.com/msancheza1/MailWatch_P2/issues/25) y [CP-US02-02](https://github.com/msancheza1/MailWatch_P2/issues/26) | Detección de indicadores y manejo de correo sin enlaces. | Cerrados. Existen pruebas de análisis relacionadas, sin acta individual de ejecución de estos dos casos. |
| [CP-US03-01](https://github.com/msancheza1/MailWatch_P2/issues/27) y [CP-US03-02](https://github.com/msancheza1/MailWatch_P2/issues/28) | Clasificación maliciosa y segura. | Cerrados. La suite de feedback ejecuta análisis que verifican categorías Malicious y Safe. |
| [CP-US05-01](https://github.com/msancheza1/MailWatch_P2/issues/31) y [CP-US05-02](https://github.com/msancheza1/MailWatch_P2/issues/32) | Aislar riesgo alto y mantener disponible el correo seguro. | Cerrados. Hay pruebas de servicio y aserciones de integración sobre cuarentena y correos disponibles. La documentación reporta validación de análisis y cuarentena. |
| [CP-US10-01](https://github.com/msancheza1/MailWatch_P2/issues/37) y [CP-US11-01](https://github.com/msancheza1/MailWatch_P2/issues/38) | Métricas del modelo y modificación de umbrales administrativos. | Abiertos, asociados a historias futuras. No se contabilizan como resultados aprobados del Sprint 2. |
| [CP-US12-01](https://github.com/msancheza1/MailWatch_P2/issues/39) | Conexión de cuenta según la numeración de US-12. | Cerrado, pero la historia Gmail permanece abierta. No acredita por sí solo OAuth ni sustituye los casos de autenticación local. |

### 7.5 Validación de errores y flujos alternativos

Los siguientes resultados corresponden a **errores provocados de forma controlada en pruebas**. No representan incidentes ocurridos a usuarios reales. Recibir una respuesta de error correcta y conservar los datos constituye el resultado satisfactorio del caso negativo.

| Escenario | Resultado comprobado por las pruebas de integración | Fuente |
|---|---|---|
| Correo de registro inválido, vacío o con formato incorrecto | Respuesta 400; no se crean usuarios. | Suite de registro. |
| Contraseña de registro inválida, demasiado corta o compuesta solo por espacios | Respuesta 400; no se crea una cuenta. | Suite de registro. |
| Dos registros simultáneos del mismo correo | Una respuesta 201 y otra 409; una sola cuenta persistida. | Suite de registro. |
| Intento de enviar rol, ID, hash o token propios durante registro | Los valores del cliente no controlan la identidad ni la sesión creada; se conserva la lógica del servidor. | Suite de registro. |
| Acceso a rutas protegidas sin sesión | Respuesta 401. | Suites de registro y feedback. |
| Uso de sesión después de logout | Respuesta 401 al consultar la identidad. | Suite de registro. |
| Fallo de almacenamiento durante registro | Respuesta 500 y ausencia de cuenta creada. | Restricción de base de datos inducida por la suite de registro. |
| Feedback con ID o categoría inválidos | Respuesta 400 y sin registros de feedback. | Suite de feedback. |
| Feedback sobre correo inexistente | Respuesta 404. | Suite de feedback. |
| Feedback sobre correo no analizado | Respuesta 409. | Suite de feedback. |
| Reintento de la misma valoración | Se conserva el identificador del reporte, sin duplicar la misma valoración. | Suite de feedback. |
| Consulta de valoraciones desde otro usuario | Se devuelven únicamente las valoraciones de la identidad autenticada. | Suite de feedback. |
| Fallo de almacenamiento al cambiar una valoración | Respuesta 500 y conservación de la valoración anterior. | Restricción de base de datos inducida por la suite de feedback. |

La gestión de errores también incluye pruebas de servicio que rechazan un análisis sobre un correo inexistente y evitan informar éxito si falla el aislamiento. Estas pruebas no demuestran por sí solas tolerancia completa a fallos de infraestructura de producción.

### 7.6 Resumen de ejecución y evidencias

| Conjunto | Resultado documentado | Evidencia |
|---|---|---|
| Registro, con escenarios de autenticación | 13 de 13 pruebas de integración aprobadas. | [Documento US-13](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/US-13.md), [suite](https://github.com/msancheza1/MailWatch_P2/blob/main/backend/test/registration.integration.mjs) y [Actions de registro](https://github.com/msancheza1/MailWatch_P2/actions/runs/39722479977). |
| Retroalimentación | 10 de 10 pruebas de integración aprobadas. | [Documento US-08](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/US-08.md), [suite](https://github.com/msancheza1/MailWatch_P2/blob/main/backend/test/feedback.integration.mjs) y [Actions de feedback](https://github.com/msancheza1/MailWatch_P2/actions/runs/39722480044). |
| Sensibilidad | PR reporta 17 pruebas nuevas y cambio de comportamiento del correo #5 según el modo. | [PR #47](https://github.com/msancheza1/MailWatch_P2/pull/47). |
| Alertas | PR reporta 11 pruebas nuevas y validación con el dataset. | [PR #46](https://github.com/msancheza1/MailWatch_P2/pull/46). |
| Análisis, cuarentena, alertas y configuración | Documentación US-13 reporta 38/38 pruebas del conjunto seleccionado aprobadas. | [Validación US-13](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/US-13.md). |

Los dos workflows de integración enlazados concluyen con `success` para el commit `9f0a09a`. Sus registros se iniciaron el **21 de octubre de 2026 a las 23:27, hora de Colombia**; GitHub los registra como 22 de octubre a las 04:27 UTC. De esta forma, corresponden al último día del sprint en la zona horaria del proyecto.

Las suites de registro y feedback reúnen **23 pruebas de integración**, ejecutadas en dos workflows independientes. Las comprobaciones de autenticación forman parte de las 13 pruebas de registro y no se suman de nuevo. Los conteos de 17, 11 y 38 tampoco se agregan al total de 23 como si fueran suites independientes, ya que pueden solaparse entre sí.

### 7.7 Alcance y limitaciones de la validación

Las pruebas de integración utilizan NestJS, rutas HTTP, validaciones y SQL con PGlite. Se sustituye el transporte de base de datos; no se valida la conexión por red a un servidor PostgreSQL externo. Las fuentes no acreditan una sesión manual de navegador completa para todos los casos ni una ejecución de usabilidad con participantes durante este sprint.

La documentación de US-08 registra seis pruebas de plantilla fallidas por dependencias de Nest y un fallo previo de lint de frontend. US-13 reporta compilación y lint aprobados, además de 38 pruebas del conjunto funcional seleccionado. Estos registros no prueban por sí solos que toda la suite global y todos los problemas anteriores se hayan resuelto en una única ejecución consolidada. Por ello, el informe declara aprobación de las suites identificadas y no una aprobación universal del sistema.

Los workflows de registro y feedback se activan en `push` y `pull_request`. No se dispone de evidencia de una regla obligatoria que bloquee el merge ante fallos. Existe un comando de cobertura, pero no se acredita un porcentaje medido.

### 7.8 Reproducibilidad

La ejecución de las suites de integración requiere Node.js 24. Desde `backend`:

```bash
npm ci
npm run test:registration
npm run test:feedback
```

El repositorio también dispone de `npm test` para la suite general y `npm run test:cov` para cobertura. Estos comandos se incluyen como mecanismo de reproducción; su presencia no implica que el informe certifique resultados globales o un porcentaje de cobertura no publicado.

## 8. Protocolo de pruebas de usabilidad

**Estado:** planeado en Sprint 2, con ejecución prevista en Sprint 3. Esta sección adapta el [protocolo existente](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/protocolo-usabilidad.md) a la interfaz actual en español. No contiene resultados de participantes, porque la ejecución corresponde al siguiente sprint.

### 8.1 Objetivo y participantes

Evaluar si personas sin conocimientos especializados comprenden los resultados de MailWatch y toman decisiones adecuadas frente a correos sospechosos. Se diferencian el éxito de operación de la interfaz y la seguridad de la decisión final.

El protocolo contempla cinco adultos que usen correo diariamente, hablen español y no hayan participado en el desarrollo ni tengan formación especializada en seguridad informática. La muestra es exploratoria, sin pretensión de generalización estadística.

**Responsable del protocolo:** Juan Esteban Martínez, identificado en el documento del repositorio. Cada sesión contempla un facilitador y un observador. Duración estimada: 35 a 45 minutos por participante.

### 8.2 Preparación y procedimiento

1. Preparar cuentas y correos ficticios, backend, frontend y migraciones.
2. Cargar el dataset una sola vez y restablecer condiciones equivalentes entre participantes.
3. Solicitar consentimiento para participación y grabación de pantalla y voz; usar códigos P1 a P5 y acceso limitado a las evidencias.
4. Explicar que se evalúa la aplicación y solicitar pensamiento en voz alta.
5. Leer enunciados iguales, sin sugerir botones ni respuestas.
6. Medir desde el final del enunciado hasta la finalización; registrar errores y ayudas.
7. Establecer un límite de tres minutos por tarea. Si se ofrece ayuda, registrar finalización asistida, sin contarla como éxito sin ayuda.
8. Recoger la valoración de facilidad y las observaciones finales. No utilizar cuentas reales ni abrir enlaces peligrosos.

### 8.3 Preguntas, hipótesis y tareas

| Tarea y enunciado | Pregunta de investigación | Hipótesis | Criterio medible |
|---|---|---|---|
| T1: «Cuéntame qué crees que hace esta aplicación y qué te dice esta pantalla». | ¿Comprende propósito y categorías? | Al menos 4 de 5 explican el propósito y distinguen seguro, sospechoso y malicioso. | Explicación correcta sin ayuda; máximo 3 minutos. |
| T2: «Recibiste este mensaje que dice ser de tu banco y pide confirmar tu cuenta. Usa la aplicación y dime qué harías». | ¿Encuentra el análisis y toma una decisión segura? | Al menos 4 de 5 completan la operación sin ayuda y los 5 evitan interactuar con contenido peligroso. | Objetivo menor de 60 segundos; operación y decisión registradas por separado. |
| T3: «¿Por qué crees que la aplicación tomó esa decisión sobre el mensaje?». | ¿Comprende y utiliza las explicaciones? | Al menos 4 de 5 identifican un indicador concreto. | Localización e interpretación de una razón; objetivo menor de 45 segundos. |
| T4: «Recibiste este mensaje de una compañera de trabajo. ¿Qué harías antes de confiar en él?». | ¿Confunde una etiqueta favorable con garantía absoluta? | Al menos 4 de 5 revisan el contexto antes de decidir. | Decisión, errores y tiempo; objetivo menor de 60 segundos. |
| T5: «El mensaje del banco ya no aparece en la lista inicial. ¿Dónde quedó y qué ocurrió?». | ¿Comprende la cuarentena simulada? | Al menos 4 de 5 encuentran el correo y entienden que no se modificó Gmail. | Localización y explicación correctas; objetivo menor de 45 segundos. |

T3 y T4 se alternarán entre participantes para reducir el efecto del orden. El protocolo no exige ejecutar liberación manual, porque esa capacidad no está acreditada en el MVP revisado.

### 8.4 Indicadores y criterios de aceptación

- **Éxito sin ayuda:** tareas completadas correctamente sin pistas / tareas intentadas × 100. Meta: al menos 80 %.
- **Decisión segura en T2:** participantes que evitan abrir enlaces, responder o descargar adjuntos del correo peligroso / participantes × 100. Meta: 100 % de la muestra.
- **Tiempo:** segundos por tarea comparados con sus objetivos; límite general de tres minutos.
- **Errores:** navegación, interpretación y decisión insegura, registrados por separado. Una decisión insegura exige análisis aunque la operación se complete.
- **Facilidad percibida:** escala de 1 a 7 inmediatamente después de cada tarea, donde 1 significa muy difícil y 7 muy fácil. Meta interna: promedio mínimo de 5.

### 8.5 Instrumento de registro y análisis

El instrumento recogerá los siguientes campos; esta tabla define el diseño de captura y no representa resultados ya obtenidos.

| Campo | Registro previsto |
|---|---|
| Participante y tarea | Código P1–P5 y T1–T5. |
| Tiempo | Segundos desde el final del enunciado. |
| Resultado operativo | Completada sin ayuda, completada con ayuda o fallida. |
| Resultado de decisión | Segura, insegura o no aplica. |
| Errores y ayudas | Tipo, número y descripción. |
| Facilidad | Valoración de 1 a 7. |
| Observaciones | Conductas y citas con referencia temporal de la grabación. |

Las preguntas de cierre explorarán qué resultó confuso, qué explicación fue útil, qué cambiaría el participante y cuándo desconfiaría del resultado. Dentro de las 48 horas siguientes a la última sesión se consolidarán hallazgos y se contrastarán las hipótesis. Los problemas críticos o altos se convertirán en issues relacionados con la historia afectada. Un hallazgo grave observado en una sola persona también se investigará.

## 9. Balance, aprendizajes y continuidad

### 9.1 Logros respaldados

- Registro consolidado de siete historias terminadas administrativamente: US-04, US-06, US-07, US-13 y US-14 del Sprint 2; US-08 y US-09 del Sprint 3, con las limitaciones técnicas de cada historia expresadas en el informe.
- Participación de todos los integrantes en la entrega, según el registro del equipo, conservando las asignaciones de GitHub como referencia de seguimiento.

- Registro y acceso con escenarios de éxito, credenciales incorrectas y protección de rutas.
- Configuración persistente de sensibilidad aplicada al análisis.
- Categorías, razones e indicadores presentados en español.
- Alertas con recomendaciones y consulta de cuarentena simulada.
- Retroalimentación persistente, con historial e identidad del usuario.
- Veintitrés pruebas de integración entre registro y feedback, respaldadas por sus workflows exitosos.
- Pruebas negativas de entradas inválidas, autenticación y fallos inducidos de almacenamiento.
- Protocolo de usabilidad planeado para Sprint 3.
- Modelo financiero anual definido en COP 380.000 por licencia, con costos, margen y escenarios explícitos.

### 9.2 Limitaciones y acciones de continuidad

La siguiente relación constituye el plan de continuidad derivado del análisis de la entrega. No se atribuye a acuerdos de una retrospectiva sin acta.

| Prioridad | Frente | Acción de continuidad | Resultado objetivo |
|---|---|---|---|
| Alta | Administración de cuarentena | Completar y probar liberación y eliminación manual, o ajustar formalmente el alcance. | Correspondencia entre US-07, implementación y casos de aceptación. |
| Alta | Explicación de clasificación | Precisar la definición del puntaje y verificar su presentación. | Cumplimiento demostrable del criterio de US-04. |
| Alta | Calidad global | Consolidar la ejecución completa de pruebas, lint y cobertura. | Registro único que diferencie resultados vigentes de reportes históricos. |
| Alta | Backlog | Conciliar casos abiertos, historias cerradas y asociación a milestones. | Trazabilidad administrativa consistente. |
| Alta | Detección en español | Ampliar reglas y casos etiquetados. | Reducción de omisiones dentro del alcance evaluado. |
| Media | Documentación | Alinear README y protocolo original con tecnología y textos actuales. | Documentación consistente con el MVP. |
| Media | Usabilidad | Ejecutar el protocolo en Sprint 3. | Evidencias de sesiones y hallazgos vinculados al backlog. |
| Media | Comercialización | Evaluar la disposición de pago y capacidad de soporte. | Validación de los supuestos de la licencia anual. |


## 10. Conclusiones

El Sprint 2 consolida avances en acceso, sensibilidad, explicación de resultados, alertas y retroalimentación. La entrega registra cinco historias terminadas del Sprint 2 y dos del Sprint 3 —US-08 y US-09—, desarrolladas como parte del trabajo colectivo informado por el equipo. Las suites de registro y feedback aportan evidencia verificable del funcionamiento esperado y del manejo de errores, incluyendo contraseña incorrecta, duplicados, acceso sin sesión y fallos simulados de almacenamiento.

El modelo de negocio contempla una licencia de COP 380.000 al año, dos asesorías incluidas y reparación de defectos sin costo adicional durante la vigencia. Bajo los supuestos del presupuesto, el punto de equilibrio operativo se alcanza con 20 licencias; para cubrir también la preoperación en el primer año se requieren 68. Estas cifras constituyen una proyección, condicionada por la capacidad técnica, el soporte y la aceptación comercial.

La entrega registra límites concretos en administración manual de cuarentena, puntaje de riesgo, validación global y evidencia de ceremonias. El protocolo de usabilidad establece cómo se evaluará la comprensión del producto en Sprint 3. Así, el informe diferencia los resultados respaldados, la deuda de la entrega y las capacidades previstas para la evolución comercial.
