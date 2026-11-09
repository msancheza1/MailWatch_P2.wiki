# Informe del Sprint 3 — MailWatch

## 1. Información general

| Campo | Información |
|---|---|
| Proyecto | MailWatch — Proyecto Integrador 2 |
| Entrega | Sprint 3 — MVP versión 3 |
| Periodo | Del __ de ______ al __ de ______ de 2026 |
| Product Owner | Milena Araque |
| Scrum Master | Mariana Sánchez |

<!-- PENDIENTE — msancheza1.
     Párrafo de presentación: qué contiene el informe y cómo se corresponde su
     estructura con el documento maestro del curso. -->

## 2. Resumen ejecutivo y objetivo del sprint

<!-- PENDIENTE — msancheza1.
     Orientación del sprint, historias comprometidas y terminadas, objetivo del
     sprint y balance general de la entrega. -->

<!-- Aporte de Juan Esteban Martínez para este resumen, si se quiere incorporar:

El protocolo de pruebas de usabilidad quedó preparado para ejecución: se actualizó a la
interfaz vigente, se elaboró el material completo de sesión y se incorporó un
procedimiento reproducible de restablecimiento entre participantes, verificado con
pruebas automatizadas. La ejecución con participantes queda pendiente. En verificación,
se ejecutó el caso CP-US10-01 sobre US-10 por vía manual y automatizada, con nueve
pruebas aprobadas; el caso confirma el control de acceso y el cálculo de las métricas, y
registra tres hallazgos, dos de severidad alta, entre ellos que dos de las tres métricas
solicitadas por la historia no pueden alimentarse desde la aplicación.
-->

### 2.1 Visión del producto y alcance actual

<!-- PENDIENTE — msancheza1.
     Visión comercial y qué parte de ella acredita este MVP. -->

## 3. Alcance, desarrollo y backlog

### 3.1 Historias terminadas del Sprint 3

<!-- PENDIENTE — msancheza1.
     Una fila por historia, con el mismo formato del Sprint 2. -->

| Historia | Responsable en GitHub | Estado del issue consultado | Balance funcional |
|---|---|---|---|
|  |  |  |  |

### 3.2 Historias pendientes o trasladadas

<!-- PENDIENTE — msancheza1.
     Historias comprometidas que no se cerraron y a qué sprint pasan. -->

| Historia | Responsable | Estado | Motivo del traslado |
|---|---|---|---|
|  |  |  |  |

### 3.3 Implementación técnica

<!-- PENDIENTE — msancheza1, con apoyo de quienes desarrollaron cada historia.
     Tecnologías, migraciones nuevas y comportamiento del motor. -->

### 3.4 Gestión del backlog y balance de cierre

<!-- PENDIENTE — msancheza1.
     Conteo de historias registradas en Done y advertencia sobre estado
     administrativo frente a cumplimiento funcional. -->

| Sprint de planificación | Historias terminadas registradas | Cantidad |
|---|---|---:|
|  |  |  |
| **Total de historias registradas** |  |  |

### 3.5 Participación colectiva del equipo

<!-- PENDIENTE — msancheza1. -->

## 4. Ceremonias y seguimiento del equipo

<!-- PENDIENTE — msancheza1.
     Fechas, medio, actividad y soporte documental de planning, seguimientos,
     review y retrospectiva. Indicar si el soporte es narrativo o audiovisual. -->

| Fecha | Medio | Actividad reportada | Soporte documental |
|---|---|---|---|
|  |  |  |  |

## 5. Caso de negocio V3 — Finanzas

<!-- PENDIENTE — josemisanfer.
     Presupuesto de preoperación y de operación: costos fijos mensuales y
     variables por usuario o cliente, con unidad, costo unitario, cantidad,
     subtotal y total. Explicar los supuestos usados. -->

## 6. Caso de negocio V3 — Riesgos

<!-- PENDIENTE — Mejia1406.
     Inventario con código, riesgo y descripción; matriz de probabilidad e
     impacto; matriz RACI que incluya a la Product Owner y los roles reales del
     equipo; al menos una estrategia de mitigación por riesgo, coherente con su
     responsable y su gravedad. -->

## 7. Casos de prueba y estrategia de automatización

### 7.1 Estrategia

<!-- PENDIENTE — OsoRr10.
     Tabla de funcionalidad, tipo de prueba y justificación; herramientas
     utilizadas; verificar que cada funcionalidad entregada tenga al menos una
     prueba de flujo exitoso y otra de flujo alternativo. -->

### 7.2 Criterio para interpretar los resultados

<!-- PENDIENTE — OsoRr10.
     Mantener la distinción del Sprint 2 entre ejecución automática
     satisfactoria, resultado reportado por la implementación y estado del
     backlog o revisión estática. -->

### 7.3 Casos de prueba del Sprint 3 y resultados respaldados

<!-- PENDIENTE — hyanesd, con los responsables de cada historia.
     Identificador, historia relacionada, precondiciones, datos, pasos,
     resultado esperado, resultado obtenido, estado y evidencia. -->

| Caso e historia | Entrada o procedimiento | Resultado esperado | Resultado documentado y estado de validación |
|---|---|---|---|
|  |  |  |  |

### 7.4 Caso CP-US10-01 — Visualizar métricas disponibles

**Estado:** ejecutado. **Responsable:** Juan Esteban Martínez.
**Caso:** [CP-US10-01](https://github.com/msancheza1/MailWatch_P2/issues/37) · **Historia:** [US-10](https://github.com/msancheza1/MailWatch_P2/issues/12) · **Documento:** [`docs/CP-US10-01.md`](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/CP-US10-01.md)

El apartado 7.4 del informe del Sprint 2 registró este caso como abierto y asociado a una historia futura. En el Sprint 3 se ejecutó.

US-10 solicita tres métricas para el administrador: precisión, errores y cantidad de correos analizados. El caso verifica dos cuestiones distintas: que el administrador acceda a las métricas y que quien no lo es no acceda; y que las cifras presentadas correspondan a lo que declaran.

La ejecución se realizó por dos vías complementarias. Primero, de forma manual sobre la aplicación en funcionamiento, con PostgreSQL en contenedor, backend y frontend activos y dos cuentas reales. Segundo, de forma automatizada sobre las rutas del servicio con PGlite como base aislada, siguiendo el método ya empleado en las suites de US-08 y US-13. Los resultados de ambas vías coinciden.

| Flujo | Procedimiento | Resultado esperado | Resultado documentado | Estado |
|---|---|---|---|---|
| Exitoso: consulta del administrador | Iniciar sesión con cuenta administradora y abrir el panel. | Se presentan las tres métricas de la historia. | Respuesta 200; la sección y sus tres tarjetas se muestran, y la entrada «Métricas» aparece en el menú. | Aprobado |
| Alternativo: cuenta sin permisos | Iniciar sesión con cuenta sin atributo de administrador. | No se presenta la sección. | Respuesta 403; desaparecen la sección y la entrada del menú. La interfaz omite el panel en lugar de mostrar un mensaje de error. | Aprobado |
| Alternativo: sin sesión iniciada | Consultar la ruta sin autorización. | Rechazo por falta de autenticación. | Respuesta 401, distinta del 403 anterior. | Aprobado |
| Cálculo de precisión y errores | Cuatro análisis revisados: tres predicciones maliciosas, de las cuales dos aciertan, y una predicción sospechosa equivocada. | Precisión de 66,67 % y dos errores sobre cuatro revisiones. | Coincide. La precisión corresponde a la clase maliciosa y no al total de aciertos del sistema. | Aprobado |
| Cálculo de correos analizados | Analizar dos veces el mismo correo. | La cifra cuenta correos distintos, no análisis. | Coincide: un correo analizado frente a dos registros de análisis. | Aprobado |
| Alimentación de las métricas desde la aplicación | Analizar correos y registrar una corrección mediante la retroalimentación de US-08. | La precisión y los errores reflejan datos. | «Sin datos» y cero errores de forma permanente. | Aprobado con hallazgo |

**Ejecución automatizada:** `npm run test:metricas`, nueve pruebas aprobadas de nueve, en [`backend/test/model-metrics.integration.mjs`](https://github.com/msancheza1/MailWatch_P2/blob/main/backend/test/model-metrics.integration.mjs). Las dos últimas documentan los límites descritos a continuación y están construidas para fallar cuando esos límites se corrijan.

**Hallazgos**

| Código | Descripción | Severidad | Registro |
|---|---|---|---|
| H-01 | Ningún punto de la aplicación escribe `expected_risk_level`. «Precisión» presenta «Sin datos» y «Errores de clasificación» presenta cero de forma permanente: dos de las tres métricas solicitadas por US-10 no pueden alimentarse desde el producto. | Alta | [#57](https://github.com/msancheza1/MailWatch_P2/issues/57) |
| H-02 | No existe un procedimiento soportado para crear una cuenta administradora. El script de creación de usuarios no asigna el atributo y ninguna ruta lo hace; la verificación requirió modificar la base de datos manualmente. | Alta | Sin registrar |
| H-03 | La tarjeta «Análisis de riesgo alto» contabiliza análisis repetidos y «Correos analizados» contabiliza correos distintos. Ambas cifras pueden no coincidir sin que ninguna sea incorrecta, y la interfaz no lo explica. | Media | Sin registrar |

Sobre H-01 se propone una vía que no exige incorporar pantallas nuevas: la retroalimentación de US-08 ya registra la clasificación automática y la valoración de la persona, que es el dato ausente. Su adopción corresponde a una decisión de equipo, dado que afecta un módulo asignado a otro integrante.

**Interpretación.** La pantalla se comporta conforme a su implementación y declara su propia limitación mediante la nota «Aún no hay revisiones humanas. Cero errores registrados no significa que el sistema no se equivoque». No obstante, un panel de evaluación que presenta de forma permanente cero errores no informa sobre el funcionamiento del modelo. Se recomienda determinar si US-10 puede considerarse terminada con dos de sus tres métricas sin fuente de datos.

**Evidencia.** Capturas de la sección de métricas con cuenta administradora y del menú con cuenta sin permisos, en [`docs/evidencia/`](https://github.com/msancheza1/MailWatch_P2/tree/main/docs/evidencia). Entrega asociada: [PR #56](https://github.com/msancheza1/MailWatch_P2/pull/56), con sus cuatro controles de integración continua aprobados.

### 7.5 Regresión y otros casos del backlog

<!-- PENDIENTE — hyanesd.
     Casos heredados de sprints anteriores y su estado actual. -->

| Casos | Propósito | Balance de evidencia |
|---|---|---|
|  |  |  |

### 7.6 Validación de errores y flujos alternativos

<!-- PENDIENTE — OsoRr10.
     Errores provocados de forma controlada en pruebas, con el resultado
     comprobado y su fuente. -->

| Escenario | Resultado comprobado por las pruebas | Fuente |
|---|---|---|
|  |  |  |

### 7.7 Resumen de ejecución y evidencias

<!-- PENDIENTE — OsoRr10. Completar con el resto de conjuntos.
     La última fila ya está diligenciada por Juan Esteban Martínez. -->

| Conjunto | Resultado documentado | Evidencia |
|---|---|---|
|  |  |  |
| Métricas del modelo (CP-US10-01) | 9 de 9 pruebas aprobadas, más ejecución manual con la aplicación en funcionamiento. | [Caso CP-US10-01](https://github.com/msancheza1/MailWatch_P2/blob/main/docs/CP-US10-01.md), [suite](https://github.com/msancheza1/MailWatch_P2/blob/main/backend/test/model-metrics.integration.mjs) y [PR #56](https://github.com/msancheza1/MailWatch_P2/pull/56). |
| Restablecimiento de condiciones para usabilidad | 5 de 5 pruebas aprobadas sobre el esquema real de las migraciones. | [Suite](https://github.com/msancheza1/MailWatch_P2/blob/main/backend/test/reset-usabilidad.integration.mjs) y [PR #56](https://github.com/msancheza1/MailWatch_P2/pull/56). |

### 7.8 Alcance y limitaciones de la validación

<!-- PENDIENTE — OsoRr10.
     Qué no demuestran las pruebas. Debe conservarse la constancia, ya
     registrada en el Sprint 2, de las seis pruebas unitarias de plantilla que
     fallan por dependencias de NestJS: siguen fallando y son anteriores a esta
     entrega. -->

### 7.9 Reproducibilidad

<!-- PENDIENTE — OsoRr10. Completar con el resto de comandos.
     Los dos últimos corresponden a las suites de Juan Esteban Martínez. -->

Desde `backend`:

```bash
npm ci
npm run test:metricas      # CP-US10-01, métricas del modelo
npm run test:usabilidad    # restablecimiento entre participantes
```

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

### 8.9 Limitación declarada

El motor detecta únicamente términos en inglés, por lo que un correo de phishing redactado en español se clasifica como seguro. En consecuencia, la prueba no puede medir la sobreconfianza en su peor caso: el participante nunca se enfrentará a un correo peligroso presentado con etiqueta favorable, que es precisamente la situación que la quinta pregunta de investigación busca provocar. Medirla exigiría incorporar un caso en español al dataset, lo que modifica los identificadores y afecta el trabajo asociado a otras historias; se propone evaluarlo en la retrospectiva.

### 8.10 Trabajo pendiente

La ejecución requiere personas y no puede anticiparse mediante preparación documental. Queda pendiente convocar a los cinco participantes, realizar las sesiones, consolidar los resultados en la plantilla y registrar los hallazgos críticos y altos como issues vinculados a la historia afectada.

## 9. Consolidación del MVP V3

<!-- PENDIENTE — hyanesd.
     Funcionalidades entregadas, enlaces al código, instrucciones para probar el
     MVP, limitaciones y errores pendientes. -->

## 10. Balance, aprendizajes y continuidad

### 10.1 Logros respaldados

<!-- PENDIENTE — msancheza1. Completar con el resto de logros.
     Los dos últimos corresponden a Juan Esteban Martínez. -->

-
-
- Caso CP-US10-01 ejecutado por vía manual y automatizada, con nueve pruebas aprobadas y tres hallazgos registrados.
- Protocolo de usabilidad actualizado a la interfaz vigente y preparado para ejecución, con material de sesión completo y restablecimiento reproducible verificado por pruebas.

### 10.2 Limitaciones y acciones de continuidad

<!-- PENDIENTE — msancheza1. Completar con el resto de frentes.
     Los tres últimos corresponden a Juan Esteban Martínez. -->

| Prioridad | Frente | Acción de continuidad | Resultado objetivo |
|---|---|---|---|
|  |  |  |  |
| Alta | Métricas del modelo | Alimentar `expected_risk_level`, previsiblemente desde la retroalimentación de US-08. | Que «Precisión» y «Errores» presenten datos y US-10 pueda acreditarse completa. |
| Alta | Cuentas administradoras | Definir un procedimiento soportado para crear una cuenta con permisos de administrador. | Que US-10 pueda demostrarse en una instalación limpia sin intervenir la base de datos. |
| Media | Usabilidad | Convocar participantes y ejecutar las sesiones. | Evidencias de sesiones y hallazgos vinculados al backlog. |

## 11. Conclusiones

<!-- PENDIENTE — msancheza1.
     Tres o cuatro párrafos: avances respaldados, estado del caso de negocio y
     límites de la entrega, diferenciando resultados verificados de estado
     administrativo. -->
