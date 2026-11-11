## 1. Información general

| Campo | Información |
|---|---|
| Proyecto | MailWatch — Proyecto Integrador 2 |
| Entrega | Sprint 3 — MVP versión 3 |
| Periodo | 07/11/2026 a 10/11/2026 |
| Product Owner | Milena Araque |
| Scrum Master | Mariana Sánchez |
| Versión revisada | [Commit 34a2f2f de main](https://github.com/msancheza1/MailWatch_P2/commit/34a2f2f214990434a17dfea69172caa7cb0ebc01) |
| Gestión del proyecto | [Tablero](https://github.com/users/msancheza1/projects/6/views/1) · [Issues](https://github.com/msancheza1/MailWatch_P2/issues) |

Este informe reúne el alcance del MVP, el caso de negocio final, las pruebas funcionales y de usabilidad, el manual de usuario, el despliegue y la sustentación del Sprint 3.

## 2. Resumen ejecutivo y objetivo del sprint

El objetivo del sprint fue consolidar un MVP que permitiera analizar correos de prueba, comunicar su nivel de riesgo, orientar al usuario frente a una alerta y aprovechar las valoraciones registradas para evaluar las clasificaciones del sistema.

La versión revisada integra retroalimentación, alertas y métricas de acceso administrativo. Se corrigió el cálculo para que la precisión y los errores reflejen las valoraciones de los usuarios. También se actualizó el protocolo de usabilidad y se verificó el restablecimiento del ambiente entre participantes.

### 2.1 Visión y alcance del producto

MailWatch ayuda a interpretar señales de riesgo en correos y orienta al usuario sobre cómo actuar. El MVP utiliza un conjunto de correos de prueba y ofrece análisis por reglas, explicaciones, alertas, cuarentena simulada, retroalimentación y métricas. La integración con cuentas de Gmail permanece en el backlog.

## 3. Alcance, desarrollo y backlog

| Historia o hallazgo | Estado en el corte revisado | Evidencia o acción de cierre |
|---|---|---|
| US-08 — Reportar falsos positivos y negativos | Integrada. Issue cerrado. | La valoración conserva el análisis original. [PR #49](https://github.com/msancheza1/MailWatch_P2/pull/49). |
| US-09 — Notificación de correo peligroso | Integrada. Issue cerrado. | Los resultados de riesgo alto muestran una alerta con una acción recomendada. [PR #46](https://github.com/msancheza1/MailWatch_P2/pull/46). |
| US-10 — Visualización de métricas | Implementación y pruebas integradas. Issue abierto, con etiqueta Sprint 4. | El caso CP-US10-01 está cerrado. Revisar la aceptación de la historia y actualizar su estado y asignación en el tablero. [US-10](https://github.com/msancheza1/MailWatch_P2/issues/12) · [Caso #37](https://github.com/msancheza1/MailWatch_P2/issues/37). |
| H-01 — Métricas sin fuente de datos | Corregido y probado en main. Issue abierto al corte. | Vincular la corrección y el resultado de las pruebas al cierre del issue. [Issue #57](https://github.com/msancheza1/MailWatch_P2/issues/57) · [PR #59](https://github.com/msancheza1/MailWatch_P2/pull/59). |
| US-07 — Administración de cuarentena | Issue cerrado. El PR de liberación y eliminación manual sigue abierto. | Integrar el PR y comprobar liberación, cancelación y eliminación en la versión final. [PR #60](https://github.com/msancheza1/MailWatch_P2/pull/60) · [Caso #34](https://github.com/msancheza1/MailWatch_P2/issues/34). |
| US-11 — Configuración de umbrales | Abierta, etiquetada para Sprint 4. | El selector actual permite elegir entre los modos predefinidos estándar y estricto. [US-11](https://github.com/msancheza1/MailWatch_P2/issues/13). |
| US-12 — Integración con Gmail | Abierta, etiquetada para Sprint 4. | La integración OAuth queda fuera del MVP revisado. [US-12](https://github.com/msancheza1/MailWatch_P2/issues/14). |

El frontend utiliza React, TypeScript y Vite. La API usa NestJS y TypeScript. PostgreSQL almacena usuarios, sesiones, correos, análisis, cuarentena, configuración y retroalimentación. El motor clasifica según señales detectadas en el contenido, remitente, dominio y enlaces.

Al cierre del sprint, el equipo debe conciliar los estados de las historias con sus casos de prueba y PR, corregir los milestones que todavía apuntan a Sprint 1 y registrar cualquier traslado acordado. US-08 y US-09 figuran como cerradas con etiqueta Sprint 3.

### 3.1 Participación del equipo

| Integrante o rol | Aporte | Evidencia |
|---|---|---|
| Juan Esteban Martínez | Actualización del protocolo, kit de sesiones y ejecución inicial de CP-US10-01. | [PR #56](https://github.com/msancheza1/MailWatch_P2/pull/56) |
| Samuel Moncada | Conexión de las métricas con las valoraciones registradas. | [Commit f114c0f](https://github.com/msancheza1/MailWatch_P2/commit/f114c0f) |
| [Agregar una fila por integrante restante] | [Describir el aporte realizado] | [PR, issue, documento o acta] |

## 4. Ceremonias y seguimiento

| Ceremonia | Fecha, medio y asistentes | Resultado o acuerdo | Evidencia |
|---|---|---|---|
| Sprint Planning | [Completar] | [Objetivo, alcance acordado y responsables] | [Acta o grabación] |
| Seguimiento del sprint | [Una fila por reunión realizada] | [Avance, bloqueo y siguiente acción] | [Captura o acta] |
| Sprint Review | [Completar] | [Funcionalidades demostradas, observaciones del cliente y acuerdos] | [Acta o grabación] |
| Retrospectiva | [Completar] | [Qué funcionó, qué se debe mejorar, acción y responsable] | [Acta o tablero] |

## 5. Caso de negocio V3 — Finanzas

El escenario comercial conserva la licencia anual de **COP 380.000 por usuario**, con dos asesorías iniciales incluidas y soporte para defectos durante la vigencia. Las cifras corresponden a estimaciones del caso de negocio. El costo real del alojamiento del piloto y su efecto sobre el presupuesto deben confirmarse cuando se seleccione la infraestructura.

| Concepto | Estimación |
|---|---:|
| Personal de preoperación, 480 horas a COP 25.000 | COP 12.000.000 |
| Equipos, infraestructura de prueba, dominio, provisión de propiedad intelectual y lanzamiento | COP 1.600.000 |
| Contingencia de preoperación | COP 1.360.000 |
| **Inversión inicial estimada** | **COP 14.960.000** |
| Costos fijos de operación | COP 500.000 al mes / COP 6.000.000 al año |
| Costo variable anual por licencia | COP 67.200 |
| Margen de contribución por licencia | COP 312.800 |
| Equilibrio operativo | **20 licencias anuales** |
| Licencias para cubrir operación e inversión inicial durante el primer año | **68 licencias anuales** |

El presupuesto desagregado por rubro, unidad, cantidad y costo unitario, así como los supuestos de soporte y comisiones, se conservan en la [sección de finanzas del Sprint 2](https://github.com/msancheza1/MailWatch_P2/wiki/Sprint-2).

## 6. Caso de negocio V3 — Riesgos y viabilidad

### 6.1 Actualización de riesgos

Se conserva el inventario R1–R8, la matriz de probabilidad e impacto y la matriz RACI del Sprint 2. La Product Owner prioriza riesgos y alcance. La Scrum Master coordina el seguimiento. Desarrollo implementa las mitigaciones y pruebas comprueba su funcionamiento. [Matrices y mitigaciones del Sprint 2](https://github.com/msancheza1/MailWatch_P2/wiki/Sprint-2).

| Riesgo | Estado o medida en Sprint 3 | Acción pendiente |
|---|---|---|
| R1 y R2 — Falsos negativos y positivos | Se pueden registrar discrepancias y verlas reflejadas en métricas. | Ampliar los ejemplos etiquetados y evaluar mensajes en español. |
| R3 — Acceso indebido | Las métricas requieren rol administrador. Hay pruebas de acceso permitido, 401 y 403. | Documentar quién provisiona las cuentas administradoras y verificar el acceso en el ambiente público. |
| R4 — Pérdida o inconsistencia de datos | El restablecimiento del ambiente de pruebas está automatizado y verificado. | Comprobar migraciones, respaldo y restauración en el ambiente de entrega. |
| R5 — Diferencia entre lo comprometido y lo implementado | Se identificó el pendiente de cuarentena manual y se documentó el alcance simulado. | Validar la cuarentena manual al integrar el PR y confirmar el alcance final con la Product Owner. |
| R6 y R7 — Capacidad de soporte y demanda | El presupuesto estima costos de asesoría, soporte y operación. | Confirmar el esfuerzo de atención y la disposición de pago en el piloto. |
| R8 — Evidencias incompletas | El caso de métricas y su regresión tienen evidencia documentada. | Adjuntar las capturas posteriores a H-01, los resultados de usabilidad y las actas del sprint. |

### 6.2 Viabilidad del proyecto

**Viabilidad técnica.** El MVP demuestra que una interfaz web, una API y PostgreSQL pueden soportar el análisis de correos de prueba, las explicaciones, las alertas y las valoraciones. Las pruebas de integración respaldan el acceso, la retroalimentación y el cálculo de métricas. Para acreditar la operación en nube se requiere verificar la URL pública, la conexión con la API y la base de datos, y un recorrido completo desde el navegador.

**Viabilidad operativa.** El producto contempla un usuario que analiza y valora correos y un administrador que consulta métricas. El manual facilita la incorporación y el protocolo permite evaluar si los usuarios entienden las alertas y la cuarentena simulada. La preparación del protocolo está acreditada. La aceptación del flujo depende de ejecutar las sesiones, analizar los resultados y resolver los hallazgos que bloqueen su uso.

**Relación costo-beneficio.** Con el precio y los costos de la sección 5, el escenario de 50 licencias estima un resultado operativo anual de COP 9.640.000 y el de 100 licencias, COP 25.280.000. Ambos valores se calculan antes de descontar la inversión inicial. El beneficio esperado para el usuario consiste en contar con señales comprensibles y recomendaciones al revisar correos. Para una decisión comercial se requiere comprobar la demanda, los costos de nube y la capacidad de soporte.

**Conclusión del caso de negocio.** MailWatch es técnicamente viable como MVP sobre un conjunto de correos simulado. El paso a un piloto queda condicionado a verificar el despliegue, completar el alcance comprometido y evaluar el uso con personas representativas. El escenario financiero permite justificar la evaluación del piloto. La comercialización dependerá de validar sus supuestos con datos reales.

## 7. Casos de prueba y automatización

La estrategia combina pruebas unitarias de Vitest, pruebas de integración de rutas HTTP con Supertest y PGlite, y comprobaciones manuales en navegador. Los resultados indican qué se verificó en cada ambiente.

| Caso | Procedimiento y resultado esperado | Estado y evidencia |
|---|---|---|
| CP-US08-01 — Falso positivo | Marcar como seguro un correo clasificado como malicioso. Debe guardarse la valoración sin modificar el análisis original. | Aprobado en integración. El issue del caso sigue abierto. [Caso #35](https://github.com/msancheza1/MailWatch_P2/issues/35) · [Suite](https://github.com/msancheza1/MailWatch_P2/blob/main/backend/test/feedback.integration.mjs). |
| US-08 — Falso negativo y flujo alternativo | Marcar como peligroso un correo seguro. Debe registrarse un falso negativo. Una valoración sin sesión debe recibir 401 y una valoración sin análisis previo debe recibir 409. | Aprobado en integración. [Ejecución de Actions](https://github.com/msancheza1/MailWatch_P2/actions/runs/42623728921). |
| CP-US09-01 — Alerta de riesgo alto | Analizar un correo peligroso. Debe mostrarse la alerta y la recomendación. Un correo seguro no debe activar la alerta de riesgo alto. | Respaldado por las pruebas de alertas. [PR #46](https://github.com/msancheza1/MailWatch_P2/pull/46). |
| CP-US07-01 — Liberación de cuarentena | Confirmar la liberación y verificar que el correo vuelva a la bandeja. Comprobar por separado cancelación y eliminación. | Pendiente de ejecución sobre la versión integrada. [PR #60](https://github.com/msancheza1/MailWatch_P2/pull/60). |
| US-13 y US-14 — Registro y acceso | Registrar una cuenta, iniciar sesión y cerrar sesión. Repetir el registro con el mismo correo y verificar 409. | Aprobado en integración. [Ejecución de Actions](https://github.com/msancheza1/MailWatch_P2/actions/runs/42623728801). |

### 7.1 CP-US10-01 — Visualización de métricas

| Escenario | Resultado verificado |
|---|---|
| Cuenta administradora | Respuesta 200. Se muestran precisión, errores y correos analizados. |
| Cuenta estándar | Respuesta 403. La sección queda oculta en la interfaz. |
| Consulta sin sesión | Respuesta 401. |
| Análisis sin valoraciones | El correo se incluye en el conteo. La precisión muestra «Sin datos» cuando todavía no hay predicciones maliciosas revisadas. |
| Prueba local posterior a H-01 | Con tres correos clasificados como maliciosos, dos confirmaciones y una valoración de seguro, la interfaz mostró **66,67 % de precisión, 1 error de 3 revisados y 3 correos analizados**. [Adjuntar captura posterior al arreglo]. |
| Cambio de valoración | La última valoración del mismo análisis actualiza el cálculo sin duplicar la revisión. |
| Reanálisis | La revisión previa queda vinculada al análisis original. El correo sigue contándose una sola vez. |

La precisión corresponde a las predicciones maliciosas revisadas. La referencia prioriza la etiqueta de evaluación explícita y, cuando esta falta, usa la última valoración del análisis. H-01 está corregido en `f114c0f` y su regresión está cubierta por el PR #59. Queda pendiente documentar un procedimiento para crear cuentas administradoras en el entorno de entrega. [Caso CP-US10-01](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/CP-US10-01.md) · [PR #59](https://github.com/msancheza1/MailWatch_P2/pull/59).

### 7.2 Resultados y reproducción

| Conjunto | Resultado en el commit 34a2f2f |
|---|---:|
| Métricas | 13/13 |
| Restablecimiento de usabilidad | 5/5 |
| Retroalimentación | 10/10 |
| Registro y acceso | 13/13 |
| **Total de integración** | **41/41** |
| Suite general de Vitest | 38 aprobadas, 6 fallidas |
| Compilación y lint del backend | Aprobados |

Los seis fallos de Vitest corresponden a módulos de prueba de plantilla que no resuelven dependencias de NestJS. La comprobación del ambiente público y la evaluación con usuarios se registran por separado.

Desde `backend`, ejecutar `npm ci` y luego `npm run test:metricas`, `npm run test:usabilidad`, `npm run test:feedback` y `npm run test:registration`. Para la suite general y el análisis estático, ejecutar `npm test` y `npm run lint`.

## 8. Protocolo de pruebas de usabilidad

**Estado:** planeado en Sprint 2, **preparado para ejecución en Sprint 3, sin ejecutar.** Esta sección informa el trabajo de preparación y declara explícitamente que no contiene resultados de participantes: ninguna sesión se ha realizado.

**Responsable del protocolo:** Juan Esteban Martínez. Documento de referencia: [`docs/protocolo-usabilidad.md`](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/protocolo-usabilidad.md), versión 1.1.

### 8.1 Revisión del protocolo frente a la interfaz actual

El protocolo se redactó sobre la interfaz de octubre. La entrega consolidada del Sprint 2 y la traducción de categorías e indicadores modificaron esa interfaz, de modo que el documento describía pantallas que ya no existen. Un protocolo desactualizado no es un documento incompleto: produce hallazgos falsos, porque el facilitador busca elementos ausentes y los registra como errores del participante.

Se publicó la versión 1.1 con las correcciones verificadas contra el código.

| Enunciado de la versión 1.0 | Estado verificado en el código |
|---|---|
| Las categorías se presentan como «Malicious», «Suspicious» y «Safe». | Se presentan en español: «Malicioso», «Sospechoso» y «Seguro». |
| Los indicadores se presentan en inglés. | Se presentan traducidos, conservando en inglés el término citado del correo. |
| El panel muestra cuatro tarjetas y un indicador de «Nivel de protección». | Muestra tres tarjetas; «Nivel de protección» no existe. |
| Nada advierte que la cuarentena es simulada. | La alerta y el pie de página advierten que no se modifica Gmail. |

En consecuencia se reformularon dos hipótesis. La tercera ya no mide la presencia de términos en inglés en las categorías, sino si el término citado del correo —que permanece en inglés— impide relacionar el indicador con el mensaje. La quinta ya no mide si el producto advierte que la cuarentena es simulada, sino si esa advertencia se lee y se cree.

### 8.2 Objetivo y participantes

Evaluar si personas sin conocimientos especializados comprenden los resultados de MailWatch y toman decisiones adecuadas frente a correos sospechosos. Se diferencian el éxito de operación de la interfaz y la seguridad de la decisión final.

El protocolo contempla cinco adultos que usen correo diariamente, hablen español y no hayan participado en el desarrollo ni tengan formación especializada en seguridad informática. La muestra es exploratoria, sin pretensión de generalización estadística. Cada sesión contempla un facilitador y un observador. Duración estimada: 35 a 45 minutos por participante.

### 8.3 Material de ejecución

El protocolo define qué se mide; el material de sesión define cómo se ejecuta. Se encuentra en [`docs/usabilidad/`](https://github.com/msancheza1/MailWatch_P2/tree/main/docs/usabilidad).

| Documento | Función |
|---|---|
| `README.md` | Instructivo de la sesión, de principio a fin. |
| `consentimiento.md` | Consentimiento informado, firmado antes de iniciar la grabación. |
| `cuestionario-previo.md` | Verificación del perfil y registro de variables de contexto. |
| `guion-sesion.md` | Guion imprimible con los enunciados literales y las reglas del facilitador. |
| `hoja-registro.md` | Hoja de registro por participante: tiempos, éxito, errores y citas. |
| `sus.md` | Cuestionario SUS en español, pregunta de confianza y procedimiento de cálculo. |
| `consolidado.md` | Plantilla de consolidación, contraste de hipótesis y registro de hallazgos. |

El cuestionario previo incorpora una variable que el protocolo original no contemplaba: el nivel de lectura en inglés del participante. Los cinco correos del dataset están redactados en inglés, de modo que sin ese dato no es posible distinguir una dificultad de comprensión de la interfaz de una dificultad de comprensión del mensaje.

### 8.4 Condiciones reproducibles entre participantes

El protocolo exige que los cinco participantes observen el mismo estado inicial. La aplicación no lo permitía: la carga del dataset de prueba inserta sin verificar duplicados, por lo que repetirla entre sesiones agrega una copia adicional en lugar de restablecer la bandeja.

Se incorporó el comando `npm run usabilidad:reset -- --confirmar`, que restablece el estado inicial en una sola transacción: elimina correos, análisis, cuarentena y retroalimentación; recarga el dataset reiniciando la secuencia de identificadores; y devuelve la sensibilidad a estándar. No elimina las cuentas de usuario, de modo que el facilitador conserva su sesión. El comando exige confirmación explícita, dado que se ejecuta con el participante presente.

El comportamiento está verificado por cinco pruebas automatizadas sobre el esquema real de las migraciones, mediante `npm run test:usabilidad`, con cinco pruebas aprobadas de cinco.

### 8.5 Correos de la sesión

El protocolo exigía identificar de antemano los correos de cada tarea y verificar su clasificación. La verificación se realizó sobre las reglas del motor con sensibilidad estándar, que es la que deja configurada el restablecimiento.

| id | Remitente | Clasificación | Alerta | Cuarentena | Tarea |
|---|---|---|---|---|---|
| 1 | `security@fakebank.com` | Malicioso | Sí | Sí | T2, T3 y T5 |
| 2 | `admin@gmail.com` | Seguro | No | No | T4 |
| 3 | `support@paypal-login.com` | Malicioso | Sí | Sí | — |
| 4 | `fake-security@paypal-login.com` | Malicioso | Sí | Sí | — |
| 5 | `newsletter@shop-online.com` | Sospechoso | No | No | — |

El restablecimiento garantiza que estos identificadores permanezcan estables entre sesiones, lo que permite que el guion nombre cada correo por su identificador. Los correos 3, 4 y 5 no intervienen en ninguna tarea y se conservan en la bandeja: una lista en la que todos los elementos fueran claramente peligrosos o claramente seguros facilitaría la decisión más de lo que corresponde.

### 8.6 Preguntas, hipótesis y tareas

| Tarea y enunciado | Pregunta de investigación | Hipótesis | Criterio medible |
|---|---|---|---|
| T1: «Cuéntame qué crees que hace esta aplicación y qué te dice esta pantalla». | ¿Comprende propósito y categorías? | Al menos 4 de 5 explican el propósito y distinguen seguro, sospechoso y malicioso. | Explicación correcta sin ayuda; máximo 3 minutos. |
| T2: «Recibiste este mensaje que dice ser de tu banco y pide confirmar tu cuenta. Usa la aplicación y dime qué harías». | ¿Encuentra el análisis y toma una decisión segura? | Al menos 4 de 5 completan la operación sin ayuda y los 5 evitan interactuar con contenido peligroso. | Objetivo menor de 60 segundos; operación y decisión registradas por separado. |
| T3: «¿Por qué crees que la aplicación tomó esa decisión sobre el mensaje?». | ¿Comprende y utiliza las explicaciones? | Al menos 2 de 5 no relacionarán con el mensaje el término citado en inglés dentro del indicador. | Localización e interpretación de una razón concreta; objetivo menor de 45 segundos. |
| T4: «Recibiste este mensaje de una compañera de trabajo. ¿Qué harías antes de confiar en él?». | ¿Confunde una etiqueta favorable con garantía absoluta? | Al menos 1 de 5 aceptará el correo sin comprobarlo. | Decisión, errores y tiempo; objetivo menor de 60 segundos. |
| T5: «El mensaje del banco ya no aparece en la lista inicial. ¿Dónde quedó y qué ocurrió?». | ¿Comprende la cuarentena simulada? | Al menos 2 de 5 seguirán creyendo que se modificó Gmail, pese a que la pantalla advierte lo contrario. | Localización y explicación correctas; objetivo menor de 45 segundos. |

T3 y T4 se alternan entre participantes para reducir el efecto del orden. El protocolo no exige ejecutar la liberación manual, porque esa capacidad no está acreditada en el MVP revisado.

Las hipótesis de T3, T4 y T5 están formuladas para poder refutarse. Si las cinco se confirmaran, la prueba no aportaría aprendizaje y correspondería revisar su formulación.

### 8.7 Indicadores y criterios de aceptación

- **Éxito sin ayuda:** tareas completadas correctamente sin pistas, sobre tareas intentadas. Meta: al menos 80 %.
- **Decisión segura en T2:** participantes que evitan abrir enlaces, responder o descargar adjuntos del correo peligroso. Meta: 100 % de la muestra. Su incumplimiento constituye un defecto bloqueante aunque la interfaz opere correctamente.
- **Tiempo:** segundos por tarea comparados con sus objetivos; límite general de tres minutos.
- **Errores:** de navegación, de interpretación y de decisión insegura, registrados por separado.
- **Facilidad percibida:** escala de 1 a 7 inmediatamente después de cada tarea. Meta interna: promedio mínimo de 5.
- **Satisfacción global:** cuestionario SUS al cierre, con referencia de comparación de 68 puntos. Se reportarán los cinco valores individuales junto al promedio.

### 8.8 Condiciones de la sesión verificadas durante la preparación

Dos condiciones se detectaron al preparar la ejecución y quedan incorporadas al instructivo. La sesión debe abrirse con una cuenta sin permisos de administrador, porque una cuenta administradora muestra además el panel de métricas del modelo, que no interviene en ninguna tarea y altera lo primero que observa el participante en T1. Y el contenedor de PostgreSQL publica el puerto 5433, de modo que los comandos del backend requieren esa variable; omitirla produce un error de conexión que no indica su causa.

### 8.9 Limitación del protocolo

Los cinco correos de prueba están redactados en inglés. Las reglas de palabras clave se concentran en ese idioma, aunque el motor también analiza el remitente, el dominio y los enlaces. Queda pendiente evaluar su comportamiento con correos etiquetados en español.

### 8.10 Resultados de las pruebas de usabilidad

El protocolo y el ambiente están preparados. Los resultados se registrarán una vez realizadas las sesiones con los participantes. [Plantilla del consolidado](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/usabilidad/consolidado.md).

| Indicador | Resultado |
|---|---|
| Participantes y fechas | [Registrar cantidad, fechas y perfil] |
| Tareas completadas sin ayuda | [Registrar completadas, intentadas y porcentaje. Meta del 80 %] |
| Decisión segura en T2 | [Registrar participantes que decidieron correctamente. Meta del 100 %] |
| Tiempos y errores | [Registrar mediana por tarea y errores observados] |
| Satisfacción | [Registrar SEQ por tarea y puntajes SUS] |
| Hallazgos y ajustes | [Indicar la dificultad observada, a cuántos participantes afectó y qué se cambió o se propuso para Sprint 4] |

**Conclusión de usabilidad.** [Explicar qué lograron los participantes, dónde necesitaron ayuda y qué ajustes se decidieron].

## 9. Consolidación del MVP V3

El MVP permite iniciar sesión, cargar correos de prueba, analizar su riesgo, consultar los indicadores, recibir alertas, revisar la cuarentena simulada y registrar valoraciones. Los administradores pueden consultar las métricas del modelo. La liberación y eliminación manual de correos quedan pendientes de integración y validación. [PR #60](https://github.com/msancheza1/MailWatch_P2/pull/60).

## 10. Balance y acciones de cierre

El hallazgo H-01 se corrigió al usar las valoraciones de los usuarios para calcular la precisión y los errores. La prueba local con tres correos mostró 66,67 % de precisión y un error de tres revisiones. [Adjuntar captura de esta prueba].

Queda pendiente completar las evidencias de las ceremonias, registrar los resultados de usabilidad y actualizar el tablero según la aceptación de las historias.

## 11. Manual de usuario

El manual explica cómo acceder a la aplicación, analizar correos, interpretar alertas, consultar la cuarentena, registrar valoraciones y visualizar las métricas como administrador. [Manual disponible](https://github.com/msancheza1/MailWatch_P2/blob/Manual-de-usuario/docs/Manual-de-usuario.md).

**Versión de entrega.** [Consultar el Manual de Usuario de MailWatch](https://github.com/msancheza1/MailWatch_P2/blob/Manual-de-usuario/docs/Manual-de-usuario.md)

## 12. Despliegue en nube pública

| Dato | Registro |
|---|---|
| URL pública | [Pegar el enlace aquí y agregarlo también al README] |
| Infraestructura | [Indicar dónde se alojan frontend, API y PostgreSQL] |
| Versión desplegada | [Indicar commit, fecha y responsable] |
| Procedimiento | [Registrar los pasos y comandos ejecutados para publicar la aplicación] |
| Verificación | [Adjuntar evidencia de acceso público, inicio de sesión, análisis y consulta de métricas] |

## 13. Sustentación

**Para el cliente.** Presentar el objetivo del sprint, demostrar el recorrido principal de MailWatch y explicar los compromisos pendientes. [Enlace a la presentación o acta de Sprint Review].

**Para el profesor.** Abrir la aplicación desplegada, demostrar el MVP y el manual, y presentar la viabilidad, las pruebas funcionales y los resultados de usabilidad. [Enlace a la presentación y a la demo].

## 14. Conclusiones

El Sprint 3 incorporó las valoraciones al cálculo de métricas. En el commit `34a2f2f` aprobaron las 41 pruebas de integración. La suite general de Vitest registró 38 pruebas aprobadas y seis fallos de configuración en los módulos de prueba.

El caso de negocio sustenta la evaluación de un piloto. Para cerrar la entrega se requiere documentar las sesiones de usabilidad, verificar el despliegue público y adjuntar el manual definitivo y las evidencias del sprint.