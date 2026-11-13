
# Sprint 3 — MailWatch

## 1. Información general

| Campo | Información |
| --- | --- |
| Proyecto | MailWatch — Proyecto Integrador 2 |
| Entrega | Sprint 3 — MVP versión 3 |
| Periodo | 07/11/2026 a 10/11/2026 |
| Product Owner | Milena Araque |
| Scrum Master | Mariana Sánchez |
| Versión de pruebas documentadas | Commit `34a2f2f` de `main` |
| Versión de código consultada | Commit `40d4c299` de `main` |
| Modalidad de entrega | Ejecución local de React/Vite, NestJS y PostgreSQL |
| Decisión de despliegue | Ejecución local sin publicación en nube pública |
| Repositorio | [MailWatch_P2](https://github.com/msancheza1/MailWatch_P2) |

Este informe reúne el alcance del MVP, el caso de negocio final, las pruebas funcionales y de usabilidad, el manual de usuario, la estrategia de despliegue y la sustentación del Sprint 3.

---

## 2. Resumen ejecutivo y objetivo del sprint

El objetivo del Sprint 3 fue consolidar un producto mínimo viable (MVP) capaz de analizar correos electrónicos, identificar posibles riesgos de seguridad y proporcionar recomendaciones comprensibles para los usuarios.

Durante este sprint se integraron las funcionalidades de retroalimentación, alertas, métricas administrativas, gestión de cuarentena y configuración de umbrales.

Adicionalmente, se incorporó la **integración real con Gmail mediante OAuth 2.0**, que permite conectar una cuenta de Google, consultar mensajes de la bandeja de entrada y analizarlos mediante el motor de reglas de MailWatch.

### 2.1 Visión y alcance del producto

MailWatch es una herramienta orientada a apoyar la identificación de amenazas presentes en correos electrónicos, especialmente aquellas relacionadas con phishing, suplantación de identidad y enlaces sospechosos.

El MVP contempla dos modalidades de análisis:

**Análisis de correos de prueba:** utiliza un dataset controlado almacenado en PostgreSQL. Permite ejecutar análisis persistentes, registrar valoraciones, mostrar alertas, gestionar una cuarentena simulada y calcular métricas.

**Análisis de correos reales:** permite conectar una cuenta Gmail mediante autorización OAuth 2.0, consultar hasta cinco mensajes del INBOX y analizarlos individualmente mediante Gmail API.

La integración con Gmail fue incorporada mediante el PR #61 y el equipo confirmó que puede conectar una cuenta real.

### 2.2 Continuidad con los Sprints 1 y 2

**Sprint 1 — Construcción de la base del MVP**

Se definieron el problema de negocio, los requisitos funcionales y no funcionales y las principales funcionalidades del sistema.

Se implementó la carga de correos desde un dataset, la extracción de características y la clasificación de mensajes según sus indicadores de riesgo.

**Sprint 2 — Ampliación funcional**

Se incorporaron funcionalidades relacionadas con autenticación, visualización de resultados, sensibilidad del análisis, cuarentena simulada y preparación del protocolo de pruebas de usabilidad.

También se desarrolló la estructura financiera del caso de negocio y el registro de riesgos.

**Sprint 3 — Consolidación del producto**

Se desarrollaron y consolidaron las funcionalidades de retroalimentación, alertas, métricas administrativas, gestión de cuarentena, umbrales configurables e integración con Gmail real.

### 2.3 Arquitectura del MVP

La arquitectura implementada está compuesta por:

- **Frontend:** React, TypeScript y Vite.
- **Backend:** NestJS y TypeScript.
- **Base de datos:** PostgreSQL.
- **Motor de análisis:** reglas heurísticas para detección de indicadores de riesgo.
- **Integración externa:** Google OAuth 2.0 y Gmail API.
- **Entorno de ejecución:** servicios locales con conexión a internet para Gmail.

Los componentes permiten separar la presentación, la lógica de negocio, el almacenamiento y la integración con servicios externos.

---

## 3. Alcance, desarrollo y backlog

### 3.1 Historias de usuario implementadas

| Historia | Funcionalidad | Estado |
| --- | --- | --- |
| US-07 | Administración de cuarentena | Integrada |
| US-08 | Reportar falsos positivos y negativos | Integrada |
| US-09 | Notificación de correos peligrosos | Integrada |
| US-10 | Visualización de métricas | Integrada |
| US-11 | Configuración de umbrales | Integrada |
| US-12 | Integración con Gmail | Integrada |
| US-13 | Registro de usuarios | Integrada |
| US-14 | Inicio de sesión | Integrada |

### 3.2 US-07 — Administración de cuarentena

La funcionalidad permite administrar los registros que MailWatch identifica como peligrosos dentro de su almacenamiento interno.

El usuario puede consultar los elementos asociados a la cuarentena simulada, así como las operaciones de liberación y eliminación implementadas.

El PR #60 incorporó las operaciones de administración manual de cuarentena.

La cuarentena utilizada por MailWatch corresponde a registros internos del sistema y no modifica directamente los mensajes de Gmail.

### 3.3 US-08 — Reportar falsos positivos y negativos

Se incorporó un mecanismo de retroalimentación que permite al usuario expresar si considera correcta la clasificación realizada por MailWatch.

Un **falso positivo** ocurre cuando el sistema identifica como peligroso un correo que realmente es seguro.

Un **falso negativo** ocurre cuando un correo peligroso es clasificado como seguro.

Las valoraciones se almacenan asociadas al análisis correspondiente, conservando la clasificación original para mantener la trazabilidad de los resultados.

Esta funcionalidad fue integrada mediante el PR #49.

### 3.4 US-09 — Notificación de correo peligroso

Cuando el sistema detecta un correo de riesgo alto, presenta una alerta visual que informa al usuario sobre la amenaza identificada.

La alerta incorpora una recomendación orientada a prevenir acciones inseguras, como ingresar información confidencial, abrir enlaces desconocidos o descargar archivos sospechosos.

La implementación se encuentra relacionada con el PR #46 y el componente `AlertaRiesgo.tsx`.

### 3.5 US-10 — Visualización de métricas

Se incorporó un panel de métricas accesible para usuarios con rol administrador.

Este panel permite consultar información relacionada con:

- Correos analizados.
- Precisión calculada a partir de valoraciones registradas.
- Errores identificados en análisis revisados.
- Resultados asociados con la retroalimentación.

El hallazgo H-01 permitió corregir la fuente de información utilizada para calcular la precisión y los errores.

La corrección se integró mediante el PR #59.

### 3.6 US-11 — Configuración de umbrales

Se implementó una funcionalidad que permite configurar los valores utilizados por el motor de clasificación.

El sistema contempla los niveles de sensibilidad estándar y estricto, además de la edición administrativa de umbrales.

La implementación incorpora:

- Módulo de configuración en el backend.
- Persistencia de valores.
- Validaciones.
- Migración SQL `005_umbrales_clasificacion.sql`.
- Pruebas de integración.

La configuración permite ajustar el comportamiento de la clasificación sin modificar directamente el código del motor.

### 3.7 US-12 — Integración con Gmail real

Una de las funcionalidades más importantes de la versión final del MVP es la integración con cuentas reales de Gmail.

La integración permite que un usuario autorice el acceso de lectura a su cuenta de Google y consulte mensajes desde MailWatch.

El mecanismo utiliza **OAuth 2.0 con `state` y PKCE S256**, evitando que la aplicación tenga que solicitar directamente la contraseña de Gmail.

El permiso utilizado es:

`https://www.googleapis.com/auth/gmail.readonly`

Este permiso permite consultar mensajes sin autorizar su modificación o eliminación.

#### Flujo de funcionamiento

1. El usuario inicia sesión en MailWatch.
2. Selecciona la opción **Conectar Gmail**.
3. La aplicación inicia el flujo de autorización de Google.
4. Google solicita el consentimiento del usuario.
5. El backend procesa el código de autorización.
6. MailWatch establece una conexión temporal con Gmail API.
7. El usuario selecciona **Cargar últimos correos**.
8. Se consultan hasta cinco mensajes del INBOX.
9. El usuario selecciona un mensaje para analizarlo.
10. MailWatch obtiene el contenido del correo y ejecuta su motor de clasificación.
11. La interfaz presenta el nivel de riesgo y los indicadores identificados.
12. El usuario puede utilizar **Desconectar Gmail** para finalizar la conexión temporal.

#### Diferencias entre las modalidades de análisis

| Característica | Dataset de prueba | Gmail real |
| --- | --- | --- |
| Origen | Dataset CSV | Cuenta Gmail autorizada |
| Obtención | Carga local | Gmail API |
| Persistencia del análisis | PostgreSQL | No automática |
| Motor de reglas | `analyzeEmail()` y `evaluateContent()` | `evaluateContent()` |
| Retroalimentación | Disponible | No integrada automáticamente |
| Métricas administrativas | Incluidas | No incluidas automáticamente |
| Cuarentena | Simulada | No modifica Gmail |
| Número de mensajes | Según dataset | Hasta cinco por consulta |

La integración con Gmail representa una ampliación del alcance inicial, porque permite evaluar mensajes reales y no únicamente ejemplos predefinidos.

Los tokens se mantienen temporalmente en memoria del backend y se asocian con la sesión correspondiente. Una desconexión local no equivale a revocar globalmente el consentimiento concedido desde Google.

---

## 4. Ceremonias y seguimiento

El seguimiento del Sprint 3 se apoyó en el tablero de GitHub Projects, las historias de usuario, los issues y los pull requests.

| Ceremonia | Actividad documentada |
| --- | --- |
| Sprint Planning | Identificación y organización de las historias del sprint |
| Seguimiento | Revisión de issues, commits y pull requests |
| Sprint Review | Consolidación del MVP V3 y revisión de funcionalidades |
| Retrospectiva | Identificación de avances, limitaciones y aspectos de mejora |

La trazabilidad de GitHub permite identificar cambios realizados, responsables técnicos, correcciones y versiones integradas.

No se dispone de actas independientes que documenten la totalidad de las reuniones Scrum.

### 4.1 Participación del equipo

| Integrante o rol | Aporte documentado |
| --- | --- |
| Juan Esteban Martínez | Actualización del protocolo y preparación del kit de usabilidad |
| Samuel Moncada | Integración de las métricas con las valoraciones registradas |
| Equipo de desarrollo | Integración del MVP, autenticación, análisis, cuarentena, umbrales y Gmail |
| Product Owner | Rol responsable de priorización y aceptación del producto |
| Scrum Master | Rol responsable de coordinación y seguimiento |

---

## 5. Caso de negocio V3 — Finanzas

La propuesta comercial contempla una licencia anual de **COP 380.000 por usuario**, con dos asesorías iniciales incluidas y soporte para defectos durante la vigencia.

### 5.1 Inversión inicial

| Concepto | Valor estimado |
| --- | ---: |
| Personal de preoperación (480 horas × COP 25.000) | COP 12.000.000 |
| Equipos, infraestructura de prueba, dominio y lanzamiento | COP 1.600.000 |
| Contingencia | COP 1.360.000 |
| **Inversión inicial total** | **COP 14.960.000** |

### 5.2 Costos y rentabilidad

| Indicador | Valor |
| --- | ---: |
| Precio anual por licencia | COP 380.000 |
| Costo variable anual por licencia | COP 67.200 |
| Margen de contribución | COP 312.800 |
| Costos fijos mensuales | COP 500.000 |
| Costos fijos anuales | COP 6.000.000 |
| Punto de equilibrio operativo | 20 licencias |
| Licencias para recuperar operación e inversión inicial en el primer año | 68 licencias |

### 5.3 Escenarios de ventas

| Licencias anuales | Resultado operativo estimado |
| --- | ---: |
| 50 licencias | COP 9.640.000 |
| 100 licencias | COP 25.280.000 |

Los resultados corresponden al escenario financiero estimado y se calculan antes de descontar la inversión inicial.

La información financiera conserva los supuestos establecidos en el Sprint 2.

---

## 6. Caso de negocio V3 — Riesgos y viabilidad

### 6.1 Actualización de riesgos

| Riesgo | Medida incorporada |
| --- | --- |
| R1 y R2 — Falsos positivos y negativos | Registro de valoraciones y visualización de métricas |
| R3 — Acceso indebido | Autenticación y restricciones por rol |
| R4 — Pérdida o inconsistencia de información | Persistencia en PostgreSQL y mecanismo de restablecimiento |
| R5 — Diferencias entre alcance e implementación | Trazabilidad de funcionalidades y limitaciones |
| R6 y R7 — Soporte y demanda | Presupuesto y análisis financiero |
| R8 — Evidencias incompletas | Registro documental de pruebas y resultados |

### 6.2 Viabilidad técnica

El MVP utiliza tecnologías ampliamente empleadas en desarrollo de software.

React y Vite permiten construir la interfaz del usuario, mientras que NestJS organiza los servicios y la lógica de negocio.

PostgreSQL permite almacenar información estructurada relacionada con usuarios, correos de prueba, análisis, configuraciones y retroalimentación.

La integración con Gmail API demuestra que el sistema puede conectarse a servicios externos y procesar mensajes reales con autorización del usuario.

### 6.3 Viabilidad operativa

MailWatch presenta una interfaz orientada a personas que necesitan interpretar riesgos en correos electrónicos sin conocimientos especializados en ciberseguridad.

Las clasificaciones y alertas permiten comprender el resultado del análisis y tomar decisiones más informadas.

El funcionamiento local permite ejecutar el MVP en un entorno controlado, conservando la posibilidad de consultar Gmail a través de internet.

### 6.4 Relación costo-beneficio

Los resultados estimados del modelo financiero muestran que el proyecto puede alcanzar su punto de equilibrio operativo bajo las condiciones planteadas.

La propuesta de valor se concentra en ofrecer una herramienta de apoyo para identificar riesgos y mejorar la comprensión de amenazas.

El escenario comercial continúa condicionado a validar demanda, costos de soporte y aceptación de usuarios.

### 6.5 Conclusión de viabilidad

MailWatch cuenta con una arquitectura funcional que combina análisis reproducible de correos de prueba e integración con Gmail real.

Su implementación permite evaluar el comportamiento del sistema y continuar mejorando la clasificación de mensajes y la experiencia del usuario.

---

## 7. Casos de prueba y automatización

La estrategia de pruebas contempla validaciones unitarias, pruebas de integración y comprobaciones de funcionamiento desde la interfaz.

Se emplean herramientas como Vitest, Supertest y PGlite.

### 7.1 Casos funcionales

| Caso | Validación | Resultado documentado |
| --- | --- | --- |
| CP-US08-01 | Registrar falso positivo | Aprobado en integración |
| US-08 | Registrar falso negativo | Aprobado en integración |
| CP-US09-01 | Mostrar alerta de riesgo alto | Respaldado por pruebas |
| CP-US07-01 | Liberar y eliminar cuarentena | Implementado; sin regresión manual integral acreditada |
| US-13 y US-14 | Registro y autenticación | Aprobado en integración |
| CP-US10-01 | Consulta de métricas administrativas | Aprobado en integración |
| US-11 | Configuración de umbrales | Suite de integración disponible |
| US-12 | Conexión y análisis de Gmail | Implementado y conexión real confirmada por el equipo |

### 7.2 Validación de métricas

Se documentaron escenarios que permiten verificar los permisos y la consistencia de los indicadores administrativos.

| Escenario | Resultado |
| --- | --- |
| Usuario administrador | Respuesta HTTP 200 |
| Usuario estándar | Respuesta HTTP 403 |
| Usuario sin sesión | Respuesta HTTP 401 |
| Análisis sin valoraciones | Precisión presentada como «Sin datos» cuando corresponde |
| Cambio de valoración | Actualización del cálculo sin duplicar revisiones |
| Reanálisis | Conservación de la relación entre valoración y análisis original |

En una prueba local posterior a la corrección H-01, se utilizaron tres correos clasificados como maliciosos, con dos confirmaciones y una valoración como seguro.

Los resultados observados fueron:

- Precisión: **66,67 %**.
- Errores: **1 de 3 revisados**.
- Correos analizados: **3**.

Este resultado corresponde al escenario local documentado y no representa una medición de precisión general del producto.

### 7.3 Resultados de pruebas automatizadas

Los resultados correspondientes al commit `34a2f2f` fueron:

| Suite | Resultado |
| --- | --- |
| Métricas | 13/13 |
| Restablecimiento de usabilidad | 5/5 |
| Retroalimentación | 10/10 |
| Registro y acceso | 13/13 |
| **Total de integración** | **41/41** |
| Vitest general | 38 aprobadas, 6 fallidas |
| Compilación del backend | Aprobada |
| Lint del backend | Aprobado |

Los seis fallos de la suite general de Vitest se relacionaron con módulos de prueba de plantilla que no resolvían dependencias de NestJS.

Estas cifras pertenecen al commit indicado y no se presentan como un resultado global de todas las pruebas sobre la última versión de `main`.

### 7.4 Comandos de verificación

Desde la carpeta `backend`:

```bash
npm ci
npm run test:metricas
npm run test:usabilidad
npm run test:feedback
npm run test:registration
npm test
npm run lint
```

### 7.5 Cobertura de Gmail real

La validación funcional comprende el siguiente recorrido:

1. Iniciar sesión en MailWatch.
2. Conectar una cuenta Gmail autorizada.
3. Completar el consentimiento OAuth 2.0.
4. Consultar hasta cinco mensajes reales.
5. Seleccionar un mensaje.
6. Ejecutar el análisis.
7. Comprobar la clasificación y los indicadores.
8. Desconectar Gmail.

La conexión con una cuenta real fue confirmada por el equipo. No se dispone de documentación que acredite todos los escenarios de error, cancelación y expiración del flujo OAuth.

---

## 8. Protocolo de pruebas de usabilidad

### 8.1 Objetivo

Evaluar si personas sin conocimientos especializados en ciberseguridad pueden comprender los resultados de MailWatch, identificar posibles amenazas y tomar decisiones seguras frente a mensajes sospechosos.

El protocolo fue diseñado en Sprint 2 y actualizado durante Sprint 3.

**Responsable:** Juan Esteban Martínez.

**Documento:** `docs/protocolo-usabilidad.md`, versión 1.1.

### 8.2 Participantes

El protocolo contempla cinco personas adultas que utilizan regularmente el correo electrónico.

Los participantes deben hablar español, no formar parte del equipo de desarrollo y no contar con formación especializada en seguridad informática.

Cada sesión contempla un facilitador y un observador, con una duración estimada de 35 a 45 minutos.

### 8.3 Materiales de evaluación

| Documento | Función |
| --- | --- |
| `README.md` | Instrucciones generales |
| `consentimiento.md` | Consentimiento informado |
| `cuestionario-previo.md` | Perfil del participante |
| `guion-sesion.md` | Desarrollo de actividades |
| `hoja-registro.md` | Registro de tiempos y errores |
| `sus.md` | Cuestionario de satisfacción |
| `consolidado.md` | Organización de resultados |

Los materiales se encuentran en `docs/usabilidad/`.

### 8.4 Actualización del protocolo

La revisión del protocolo permitió ajustar sus instrucciones a la interfaz vigente.

| Versión anterior | Versión actual |
| --- | --- |
| Categorías en inglés | Categorías en español |
| Indicadores en inglés | Indicadores traducidos |
| Cuatro tarjetas y nivel de protección | Tres tarjetas |
| Sin advertencia clara sobre cuarentena | Advertencia sobre cuarentena simulada |

### 8.5 Condiciones reproducibles

Se implementó un procedimiento de restablecimiento del ambiente para que los participantes puedan realizar las tareas bajo condiciones equivalentes.

El comando utilizado es:

```bash
npm run usabilidad:reset -- --confirmar
```

Este procedimiento elimina datos de prueba relacionados con correos, análisis, cuarentena y retroalimentación, recarga el dataset inicial y restablece la sensibilidad estándar.

El restablecimiento no elimina las cuentas de usuario.

Las cinco pruebas automatizadas correspondientes al mecanismo de restablecimiento fueron aprobadas.

### 8.6 Correos utilizados

| ID | Remitente | Clasificación | Alerta | Cuarentena |
| --- | --- | --- | --- | --- |
| 1 | security@fakebank.com | Malicioso | Sí | Sí |
| 2 | admin@gmail.com | Seguro | No | No |
| 3 | support@paypal-login.com | Malicioso | Sí | Sí |
| 4 | fake-security@paypal-login.com | Malicioso | Sí | Sí |
| 5 | newsletter@shop-online.com | Sospechoso | No | No |

### 8.7 Tareas e hipótesis

| Tarea | Objetivo | Criterio |
| --- | --- | --- |
| T1 | Comprender el propósito y las categorías | Al menos 4 de 5 participantes |
| T2 | Analizar un correo peligroso y decidir correctamente | Al menos 4 de 5 operan sin ayuda y todos evitan acciones inseguras |
| T3 | Comprender los indicadores | Interpretación de razones concretas |
| T4 | Evaluar un correo clasificado como seguro | Identificación de decisiones inseguras |
| T5 | Comprender la cuarentena simulada | Explicación correcta del funcionamiento |

### 8.8 Indicadores de aceptación

- **Éxito sin ayuda:** meta mínima del 80 %.
- **Decisión segura ante correo peligroso:** meta del 100 %.
- **Tiempo por tarea:** comparación con objetivos establecidos.
- **Errores:** clasificación de navegación, interpretación y decisiones inseguras.
- **Facilidad percibida:** promedio objetivo de al menos 5/7.
- **Satisfacción global:** cuestionario SUS con referencia de 68 puntos.

### 8.9 Resultados de usabilidad

El proyecto dispone del protocolo y de la preparación técnica del entorno.

Sin embargo, en la documentación revisada no se registran cinco sesiones ejecutadas con participantes.

| Indicador | Estado documentado |
| --- | --- |
| Cinco participantes evaluados | Sin registro de ejecución |
| Éxito sin ayuda | No medido |
| Decisiones seguras | No medido |
| Tiempos | No medidos |
| Errores | No medidos |
| Facilidad percibida (SEQ) | No medida |
| Satisfacción SUS | No medida |

**Conclusión:** se completó el diseño metodológico y la preparación técnica de las pruebas. No existen resultados empíricos suficientes para afirmar el cumplimiento de las metas de usabilidad.

---

## 9. Consolidación del MVP V3

La versión final integra las funcionalidades desarrolladas durante los tres sprints.

### 9.1 Funcionalidades principales

- Registro e inicio de sesión.
- Autenticación y autorización.
- Carga del dataset de prueba.
- Análisis de correos mediante reglas heurísticas.
- Clasificación como seguro, sospechoso o malicioso.
- Visualización de indicadores.
- Alertas ante correos peligrosos.
- Cuarentena simulada.
- Liberación y eliminación de registros internos.
- Retroalimentación de clasificaciones.
- Métricas administrativas.
- Configuración de umbrales.
- Conexión real con Gmail.
- Consulta de mensajes reales.
- Análisis individual de mensajes Gmail.
- Desconexión de la cuenta.

### 9.2 Flujos complementarios

**Flujo A — Dataset**

El usuario carga un conjunto controlado de mensajes y ejecuta el análisis.

Los resultados se almacenan en PostgreSQL y pueden utilizarse para retroalimentación, métricas y cuarentena simulada.

**Flujo B — Gmail real**

El usuario conecta su cuenta mediante OAuth 2.0.

MailWatch consulta mensajes reales y permite analizarlos utilizando el motor de clasificación.

Este análisis no incorpora automáticamente los mensajes al historial persistido del dataset.

### 9.3 Recorrido funcional

1. Acceder a MailWatch.
2. Iniciar sesión.
3. Cargar el dataset o conectar Gmail.
4. Seleccionar el mensaje.
5. Ejecutar el análisis.
6. Consultar la clasificación.
7. Interpretar los indicadores.
8. Seguir las recomendaciones.
9. Utilizar las funciones adicionales disponibles según el flujo.
10. Cerrar sesión.

### 9.4 Limitaciones del MVP

MailWatch utiliza reglas heurísticas, por lo que sus resultados deben interpretarse como apoyo para evaluar riesgos.

La clasificación «Seguro» no garantiza que un correo esté completamente libre de amenazas.

La cuarentena simulada no reemplaza los mecanismos de protección de Gmail.

El sistema tampoco realiza inspección antivirus de adjuntos ni filtrado permanente de mensajes en cuentas conectadas.

---

## 10. Balance y acciones de cierre

El Sprint 3 consolidó las funcionalidades principales del producto.

Entre los avances se encuentran la corrección del cálculo de métricas, la integración de retroalimentación, la configuración de umbrales y la conexión real con Gmail.

### 10.1 Balance técnico

| Área | Resultado |
| --- | --- |
| Autenticación | Implementada |
| Motor de clasificación | Implementado |
| Retroalimentación | Integrada |
| Alertas | Integradas |
| Métricas | Corregidas |
| Umbrales | Implementados |
| Cuarentena | Administración integrada |
| Gmail real | Integrado mediante OAuth 2.0 |
| Pruebas | Suites automatizadas documentadas |
| Distribución | Ejecución local |

### 10.2 Hallazgos relevantes

La implementación permitió identificar la importancia de mantener consistencia entre resultados de análisis, valoraciones y métricas administrativas.

También evidenció que la conexión con Gmail requiere distinguir el análisis temporal de mensajes reales del análisis persistido del dataset.

La revisión documental identificó diferencias históricas en etiquetas y milestones del backlog, así como ausencia de evidencia formal para algunas actividades de usabilidad y ceremonias Scrum.

### 10.3 Conclusión del balance

El MVP V3 amplió su funcionalidad y dispone de una arquitectura modular para continuar incorporando mejoras.

La integración con Gmail representa uno de los avances más importantes, al permitir conectar el prototipo con información real mediante autorización del usuario.

---

## 11. Manual de usuario

El proyecto cuenta con un manual que describe los principales procedimientos de utilización de MailWatch.

La versión de referencia se encuentra en la rama `Manual-de-usuario`.

### 11.1 Registro e inicio de sesión

El usuario accede a la aplicación e ingresa sus credenciales.

Cuando no tiene una cuenta, utiliza la funcionalidad de registro.

Una vez autenticado, puede acceder a las funciones habilitadas para su rol.

### 11.2 Análisis del dataset

1. Ingresar al panel principal.
2. Cargar el conjunto de correos de prueba.
3. Seleccionar un mensaje.
4. Ejecutar su análisis.
5. Consultar el nivel de riesgo y los indicadores.

### 11.3 Interpretación de resultados

MailWatch utiliza tres clasificaciones:

| Clasificación | Significado |
| --- | --- |
| Seguro | No se detectaron suficientes señales de riesgo para clasificarlo en niveles superiores |
| Sospechoso | Se identificaron indicadores que requieren precaución |
| Malicioso | Se identificaron señales de riesgo elevado |

### 11.4 Alertas y recomendaciones

Cuando se identifica riesgo alto, MailWatch muestra una alerta con recomendaciones.

El usuario debe evitar interactuar con enlaces, archivos o solicitudes de información sospechosas.

### 11.5 Cuarentena simulada

Los registros identificados como peligrosos pueden incorporarse a la cuarentena interna del sistema.

La administración de esta cuarentena no modifica la bandeja Gmail del usuario.

### 11.6 Retroalimentación

El usuario puede indicar si considera correcta la clasificación del correo.

Estas valoraciones se almacenan asociadas al análisis para calcular indicadores administrativos.

### 11.7 Métricas administrativas

Los usuarios autorizados con rol administrador pueden consultar los indicadores de clasificación y los errores registrados.

La información presentada se calcula sobre los análisis persistidos y revisados.

### 11.8 Configuración de umbrales

La administración permite ajustar los parámetros utilizados por el motor de reglas.

Los cambios deben cumplir las validaciones establecidas por el sistema.

### 11.9 Conexión de Gmail real

1. Ingresar a MailWatch.
2. Seleccionar **Conectar Gmail**.
3. Autorizar la cuenta Google.
4. Aceptar el permiso de lectura.
5. Regresar a MailWatch.
6. Seleccionar **Cargar últimos correos**.
7. Elegir un mensaje.
8. Presionar **Analizar**.
9. Consultar el resultado.
10. Utilizar **Desconectar Gmail** para finalizar la conexión temporal.

El sistema únicamente solicita permisos de lectura y no modifica los mensajes reales.

---

## 12. Estrategia de distribución local y decisión frente al despliegue en nube pública

### 12.1 Decisión técnica

MailWatch fue concebido como una herramienta de apoyo individual para la revisión y clasificación del riesgo presente en correos electrónicos.

El equipo decidió ejecutar el MVP en un entorno local y controlado en lugar de publicarlo como un servicio abierto en una nube pública.

Esta decisión responde a la orientación del prototipo y a la necesidad de mantener un ambiente controlado durante su desarrollo y evaluación.

La ejecución local permite conservar el funcionamiento del frontend, backend y base de datos, así como la integración con Gmail API mediante una conexión a internet.

### 12.2 Relación con la rúbrica

La guía académica del Sprint 3 contempla el despliegue en una nube pública y la documentación de una URL accesible desde internet.

Para esta entrega se eligió una modalidad local.

| Criterio | Estado |
| --- | --- |
| Despliegue en nube pública | No realizado |
| URL pública | No disponible |
| Ejecución local | Modalidad seleccionada |
| Frontend | React y Vite |
| Backend | NestJS |
| Base de datos | PostgreSQL |
| Gmail API | Integración externa funcional |
| Instalador autónomo | No acreditado |

La ejecución local se documenta como decisión de producto y no como cumplimiento literal del requisito de nube pública.

### 12.3 Arquitectura del entorno

```text
Equipo local
│
├── Frontend
│   ├── React
│   ├── TypeScript
│   └── Vite
│       http://localhost:5173
│
├── Backend
│   ├── NestJS
│   ├── Autenticación
│   ├── Motor de clasificación
│   ├── Alertas
│   ├── Retroalimentación
│   ├── Métricas
│   ├── Cuarentena
│   └── Integración Gmail
│       http://localhost:3000
│
└── PostgreSQL
    ├── Usuarios
    ├── Sesiones
    ├── Correos de prueba
    ├── Análisis
    ├── Valoraciones
    └── Configuración

Internet
│
└── Google OAuth 2.0 y Gmail API
```

### 12.4 Procedimiento de ejecución local

**Paso 1 — Clonar el repositorio**

```bash
git clone https://github.com/msancheza1/MailWatch_P2.git
cd MailWatch_P2
```

**Paso 2 — Preparar PostgreSQL**

Configurar la base de datos local conforme a las variables de entorno y al procedimiento técnico del proyecto.

**Paso 3 — Iniciar el backend**

```bash
cd backend
npm ci
npm run db:migrate
npm run start:dev
```

El backend utiliza la dirección:

`http://localhost:3000`

**Paso 4 — Iniciar el frontend**

```bash
cd frontend
npm ci
npm run dev
```

La interfaz utiliza la dirección:

`http://localhost:5173`

**Paso 5 — Configuración de Gmail**

El backend requiere las siguientes variables de entorno:

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=
```

Estas variables deben configurarse utilizando las credenciales autorizadas de Google Cloud correspondientes a la aplicación.

No deben publicarse credenciales ni tokens en el repositorio.

**Paso 6 — Verificación funcional**

Una vez iniciados los servicios, el usuario puede ingresar a MailWatch, utilizar el dataset de prueba y conectar una cuenta Gmail autorizada para analizar mensajes reales.

### 12.5 Seguridad y mantenimiento

La implementación utiliza OAuth 2.0 para solicitar autorización a Google.

El permiso `gmail.readonly` restringe las operaciones sobre los mensajes consultados.

La gestión temporal de los tokens se realiza desde el backend y las credenciales del cliente OAuth no deben exponerse en el navegador.

En la operación local también es necesario proteger las variables de entorno, las sesiones y la base de datos PostgreSQL.

### 12.6 Conclusión sobre distribución

MailWatch dispone de una arquitectura que permite ejecutar sus componentes en un ambiente local y conectarse con servicios externos.

La decisión de no implementar un despliegue público responde al alcance definido por el equipo.

No se acredita un instalador autónomo de escritorio ni una URL pública de acceso al producto.

---

## 13. Sustentación

La sustentación del Sprint 3 se orienta a presentar el producto final, explicar las funcionalidades desarrolladas y demostrar la solución implementada.

### 13.1 Presentación del problema

El proyecto surge de la necesidad de apoyar a los usuarios en la identificación de correos potencialmente peligrosos.

MailWatch permite analizar señales relacionadas con remitentes, dominios, enlaces y contenido, presentando resultados comprensibles.

### 13.2 Presentación del MVP

La demostración contempla los siguientes aspectos:

1. Arquitectura general.
2. Registro e inicio de sesión.
3. Análisis del dataset.
4. Clasificación de correos.
5. Alertas.
6. Cuarentena simulada.
7. Retroalimentación.
8. Métricas.
9. Configuración de umbrales.
10. Integración con Gmail real.

### 13.3 Demostración de Gmail

La integración con Gmail permite evidenciar la evolución del MVP desde un análisis de datos controlados hacia una consulta real de mensajes.

El recorrido comprende la autorización OAuth 2.0, la consulta de la bandeja de entrada, la selección de un mensaje y la visualización de su clasificación.

El equipo puede explicar que esta funcionalidad requiere internet, pero que la aplicación continúa ejecutándose localmente.

### 13.4 Explicación de decisiones técnicas

La sustentación contempla la justificación de las tecnologías utilizadas y la separación de responsabilidades entre frontend, backend y almacenamiento.

También se explica la diferencia entre el análisis persistido del dataset y el análisis temporal de mensajes obtenidos desde Gmail.

### 13.5 Evidencias documentales

Las historias de usuario, el historial de cambios, los pull requests y las pruebas automatizadas aportan trazabilidad al desarrollo.

No se identificaron actas o grabaciones que permitan acreditar documentalmente la realización de todas las actividades de sustentación.

---

## 14. Conclusiones

El Sprint 3 permitió consolidar una versión más completa de MailWatch, integrando las funcionalidades principales desarrolladas durante el proyecto.

La retroalimentación permite identificar discrepancias en las clasificaciones realizadas por el sistema y proporciona información que se utiliza para calcular métricas administrativas.

Las alertas y recomendaciones ayudan a interpretar resultados de riesgo elevado, mientras que la cuarentena simulada permite demostrar un mecanismo interno de administración de mensajes.

La configuración de umbrales amplía las posibilidades de ajuste del motor de clasificación.

La integración de Gmail mediante OAuth 2.0 constituye uno de los avances más significativos del proyecto, porque permite conectar cuentas reales y analizar mensajes sin solicitar directamente la contraseña del usuario.

El MVP mantiene dos modalidades complementarias: análisis persistido del dataset y análisis bajo demanda de mensajes reales.

La arquitectura basada en React, NestJS y PostgreSQL permite separar las responsabilidades del sistema y facilita su mantenimiento.

En materia de calidad, se documentaron 41 pruebas de integración aprobadas en el commit `34a2f2f`, mientras que la suite general de Vitest presentó 38 pruebas aprobadas y seis fallos asociados con módulos de prueba.

El proyecto se entrega bajo una modalidad de ejecución local. Esta decisión responde al enfoque del prototipo, aunque no satisface literalmente el criterio académico de despliegue en nube pública.

En conjunto, MailWatch demuestra una propuesta técnicamente viable como MVP de apoyo a la identificación de riesgos en correos electrónicos, con posibilidades de evolución mediante mejoras del motor de clasificación, ampliación de pruebas y fortalecimiento de la experiencia de usuario.

---

## 15. Matriz final de cumplimiento de la rúbrica

| Componente | Peso | Evidencia | Estado documentado |
| --- | ---: | --- | --- |
| Caso de negocio final | 10 % | Finanzas, riesgos y viabilidad | Documentado |
| Resultados de usabilidad | 20 % | Protocolo y kit de evaluación | Sin cinco sesiones ejecutadas acreditadas |
| Manual de usuario | 20 % | Manual en rama de documentación | Versión base disponible; actualizaciones recientes no acreditadas |
| Despliegue de aplicación | 10 % | Arquitectura y ejecución local | Sin despliegue público |
| Desarrollo del producto final | 20 % | Historias, código y pruebas | Funcionalidades integradas |
| Presentación y sustentación | 20 % | Recorrido técnico documentado | Sin actas o grabaciones acreditadas |

### 15.1 Estado documental

El repositorio cuenta con la implementación del MVP, las historias de usuario, la trazabilidad de desarrollo, la integración con Gmail y los resultados de pruebas automatizadas documentados.

La revisión distingue entre funcionalidades implementadas, pruebas ejecutadas y actividades académicas cuya evidencia no está disponible.

### 15.2 Fuentes y control de versiones

- [Repositorio MailWatch_P2](https://github.com/msancheza1/MailWatch_P2)
- Wiki Sprint 1 — Requisitos, arquitectura inicial y caso de negocio.
- Wiki Sprint 2 — Finanzas, riesgos, funcionalidades y protocolo.
- Wiki Sprint 3 — Consolidación final del MVP.
- GitHub Projects — Seguimiento del backlog.
- Commit de referencia del código: `40d4c299`.
- Commit de referencia de pruebas: `34a2f2f`.
- PR #49 — Retroalimentación.
- PR #46 — Alertas.
- PR #59 — Corrección de métricas.
- PR #60 — Administración de cuarentena.
- PR #61 — Integración real con Gmail.

---

**MailWatch — Proyecto Integrador 2**

**Sprint 3 — MVP versión 3**

**Corte documental: 12 de noviembre de 2026**
