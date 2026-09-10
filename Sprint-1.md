# Proyecto Integrador II - MailWatch
 
# Sprint 1
 
---
 
# Introducción
 
El presente documento contiene la documentación correspondiente al Sprint 1 del proyecto MailWatch.
 
Durante este sprint se inicia la implementación del producto software, desarrollando una primera versión funcional del MVP enfocada en el análisis inicial de correos electrónicos y la identificación de posibles amenazas asociadas a phishing.
 
El Sprint 1 busca validar la lógica principal del producto antes de realizar integraciones externas como Gmail API y servicios adicionales.
 
---
 
# Cambios planteados después del Review Sprint 0
 
Durante la revisión del Sprint 0 se identificaron oportunidades de mejora relacionadas con:
 
- Organización del backlog.
- Relación entre épicas, historias de usuario y requisitos.
- Definición del alcance real del MVP.
- Decisiones tecnológicas.
- Definición de requisitos no funcionales medibles.
A partir de esta retroalimentación se realizaron los siguientes cambios.
 
---
 
# 1. Organización del backlog
 
## Situación anterior
 
El backlog permitía gestionar historias de usuario, pero no mostraba claramente la relación entre:
 
- Épicas.
- Historias de usuario.
- Requisitos funcionales.
- Criterios de aceptación.
- Casos de prueba.
## Mejora implementada
 
Se reorganizó el backlog utilizando la siguiente estructura:
 
```
Épica
|
└── Historia de usuario
|
└── Criterios de aceptación
|
└── Casos de prueba
```
 
Esto permite tener trazabilidad completa durante el desarrollo.
 
---
 
# 2. Definición del MVP
 
Durante el Sprint 0 existía una diferencia entre las funcionalidades consideradas parte del MVP, especialmente respecto a Gmail y la cuarentena.
 
Para Sprint 1 se define:
 
## Funcionalidades incluidas
 
| Funcionalidad | Estado |
|-|-|
|Recepción de correos mediante dataset|Sprint 1|
|Análisis de características del correo|Sprint 1|
|Clasificación del correo|Sprint 1|
|Cuarentena simulada|Sprint 1|
 
---
 
# 3. Arquitectura definitiva
 
## Frontend
 
### Electron + React + TypeScript
 
Responsabilidades:
 
- Interfaz gráfica.
- Visualización de resultados.
- Interacción con usuario.
---
 
## Backend
 
### Next.js + TypeScript
 
Responsabilidades:
 
- Procesamiento de correos.
- Ejecución del análisis.
- Gestión de información.
---
 
## Motor de análisis
 
### Rule-Based Risk Engine (TypeScript)
 
Implementación inicial:
 
Motor basado en reglas.
 
Analiza:
 
- Remitente.
- Dominio.
- Asunto.
- Contenido.
- URLs.
- Adjuntos.
---
 
## Base de datos
 
### PostgreSQL
 
Almacena:
 
- Correos analizados.
- Resultados.
- Historial.
---
 
# 4. Requisitos no funcionales
 
|ID|Requisito|Métrica|
|-|-|-|
|RNF-01|Seguridad|No almacenar credenciales sensibles|
|RNF-02|Rendimiento|Análisis menor a 5 segundos|
|RNF-03|Usabilidad|Resultado comprensible para usuario final|
|RNF-04|Calidad|Uso de estándares definidos|
|RNF-05|Mantenibilidad|Código organizado por módulos|
 
---
 
# Sección 1. Primera versión del Caso de Negocio
 
# 1.1 Descripción del negocio
 
## Descripción del negocio
 
MailWatch es una solución software orientada a mejorar la seguridad del correo electrónico mediante la identificación temprana de mensajes potencialmente maliciosos.
 
Actualmente, organizaciones y usuarios utilizan diariamente el correo electrónico como medio principal de comunicación. Sin embargo, este canal también representa uno de los principales vectores utilizados para ataques como:
 
- Phishing.
- Suplantación de identidad.
- Robo de información.
- Distribución de malware.
El problema identificado es que muchos usuarios reciben correos sospechosos y no cuentan con herramientas que les permitan interpretar fácilmente si un mensaje representa un riesgo.
 
MailWatch busca apoyar este proceso mediante un sistema capaz de analizar características del correo y entregar una clasificación de riesgo.
 
---
 
# Misión
 
Desarrollar una solución tecnológica que facilite la identificación de amenazas presentes en correos electrónicos mediante análisis automatizado, ayudando a usuarios y organizaciones a fortalecer su seguridad digital.
 
---
 
# Visión
 
Convertirse en una herramienta de apoyo para la protección del correo electrónico, incorporando progresivamente nuevas capacidades de análisis e integración con plataformas externas.
 
---
 
# Sección 2. Análisis de mercado
 
# Investigación de mercado
 
Actualmente existen soluciones enfocadas en seguridad del correo electrónico.
 
## Microsoft Defender for Office 365
 
Características:
 
- Protección contra phishing.
- Análisis de amenazas.
- Protección empresarial.
---
 
## Google Workspace Security
 
Características:
 
- Filtrado de spam.
- Detección de amenazas.
- Alertas de seguridad.
---
 
## Proofpoint Email Protection
 
Características:
 
- Protección avanzada empresarial.
- Prevención de pérdida de información.
- Análisis de amenazas.
---
 
## Oportunidad identificada
 
Muchas soluciones actuales están dirigidas principalmente a grandes empresas con infraestructura especializada.
 
MailWatch busca ofrecer una alternativa más sencilla para organizaciones pequeñas y usuarios que necesitan apoyo para interpretar riesgos presentes en sus correos.
 
---
 
# Segmentación del mercado
 
## Pequeñas y medianas empresas
 
Necesidades:
 
- Protección contra phishing.
- Reducción de errores humanos.
- Soluciones accesibles.
---
 
## Instituciones educativas
 
Necesidades:
 
- Protección de información.
- Prevención de ataques.
- Concientización.
---
 
## Usuarios individuales
 
Necesidades:
 
- Identificación sencilla de amenazas.
- Alertas comprensibles.
---
 
# Clientes objetivo
 
## Empresas pequeñas
 
Son clientes potenciales porque:
 
- Dependencia alta del correo.
- Recursos limitados en ciberseguridad.
- Necesidad de soluciones simples.
---
 
## Áreas administrativas
 
Usuarios que manejan:
 
- Facturas.
- Solicitudes.
- Información externa.
---
 
## Instituciones educativas
 
Por manejar información sensible de estudiantes y personal administrativo.
 
---
 
# Sección 3. Producto o servicio
 
# Descripción del producto
 
MailWatch es una aplicación de seguridad informática que analiza correos electrónicos para identificar posibles amenazas.
 
El sistema evalúa:
 
- Remitente.
- Dominio.
- Contenido.
- Palabras sospechosas.
- Enlaces.
- Archivos adjuntos.

Como resultado genera una clasificación:
 
- Safe.
- Suspicious.
- Malicious.
---
 
# Propuesta de valor
 
MailWatch permite que usuarios y organizaciones puedan identificar riesgos en sus correos electrónicos mediante un análisis automatizado y fácil de interpretar.
 
La propuesta se relaciona con las épicas:
 
## EPIC-01: Análisis de correos
 
Permite identificar características sospechosas antes de la interacción del usuario.
 
## EPIC-02: Clasificación del riesgo
 
Permite entregar una interpretación clara del nivel de amenaza.
 
## EPIC-03: Protección del usuario
 
Permite reducir errores humanos mediante alertas y aislamiento.
 
---
 
# Casos de prueba
 
# Diseño de casos de prueba
 
Los casos de prueba fueron diseñados siguiendo la relación:
 
**Historia de usuario → Criterio de aceptación → Caso de prueba**
 
Los casos se definieron teniendo en cuenta las funcionalidades implementadas en el backend y los escenarios establecidos para cada historia de usuario.
 
---
 
## US-01 Recepción de correos
 
### CP-US01-01
 
**Tipo:** Happy Path
 
**Entrada:**
 
Dataset válido de correos electrónicos en formato CSV, con los campos necesarios para realizar el registro:
 
- `sender`
- `recipient`
- `subject`
- `content`
- `received_date`
- `has_attachment`
**Procedimiento:**
 
Se carga el dataset de correos mediante el servicio de recepción.
 
**Resultado esperado:**
 
El sistema procesa correctamente el archivo, inserta los correos que contienen los campos obligatorios y muestra el mensaje:
 
> `Dataset cargado correctamente`
 
Además, se informa la cantidad de correos insertados.
 
**Resultado obtenido:**
 
Prueba exitosa. Los correos que contienen la información requerida pueden ser procesados y almacenados en la base de datos.
 
---
 
### CP-US01-02
 
**Tipo:** Flujo alternativo
 
**Entrada:**
 
Correo sin uno o más campos obligatorios, por ejemplo:
 
- `sender`
- `subject`
- `content`
**Procedimiento:**
 
Se procesa un dataset que contiene un correo con información incompleta.
 
**Resultado esperado:**
 
El sistema omite el correo que no contiene los campos obligatorios y continúa con el procesamiento de los demás registros válidos.
 
**Resultado obtenido:**
 
Prueba exitosa. Los registros que no contienen la información obligatoria no son insertados.
 
---
 
## US-02 Análisis de correo
 
### CP-US02-01
 
**Tipo:** Happy Path
 
**Entrada:**
 
Correo con diferentes indicadores de riesgo, como:
 
- Remitente con dominio sospechoso.
- URL potencialmente peligrosa.
- Palabras relacionadas con riesgo como `password`, `verify`, `urgent`, `account`, `login`, `security` o `reset`.
**Procedimiento:**
 
Se ejecuta el análisis sobre el correo almacenado.
 
**Resultado esperado:**
 
El sistema identifica los indicadores encontrados y asigna un nivel de riesgo de acuerdo con la cantidad de indicadores detectados:
 
| Indicadores detectados | Nivel de riesgo |
|---|---|
| 0 indicadores | `LOW` |
| 1 o 2 indicadores | `MEDIUM` |
| 3 o más indicadores | `HIGH` |
 
**Resultado obtenido:**
 
Prueba exitosa. El sistema identifica los indicadores encontrados en el correo y genera el nivel de riesgo correspondiente.
 
---
 
### CP-US02-02
 
**Tipo:** Flujo alternativo
 
**Entrada:**
 
Correo sin enlaces y sin indicadores evidentes de riesgo.
 
**Procedimiento:**
 
Se ejecuta el análisis sobre el correo.
 
**Resultado esperado:**
 
El sistema continúa con el análisis aunque el correo no contenga URLs. Si no se encuentran indicadores, el correo queda con un nivel de riesgo `LOW`.
 
**Resultado obtenido:**
 
Prueba exitosa. La ausencia de enlaces no impide que el sistema continúe realizando el análisis.
 
---
 
## US-03 Clasificación del correo
 
### CP-US03-01
 
**Tipo:** Happy Path
 
**Entrada:**
 
Correo con un score de riesgo de `90` y múltiples razones asociadas:
 
- Dominio sospechoso.
- URL peligrosa.
- Lenguaje urgente.
**Procedimiento:**
 
Se envía una solicitud `POST` al endpoint `/risk-classification` con el score y las razones correspondientes.
 
**Resultado esperado:**
 
El sistema debe clasificar el correo como `Malicious`. La respuesta esperada es:
 
```text
score: 90
category: Malicious
```
 
junto con las razones recibidas.
 
**Resultado obtenido:**
 
Prueba exitosa.
 
La prueba realizada mediante el endpoint devolvió:
 
| score | category | reasons |
|---|---|---|
| 90 | Malicious | {Dominio sospechoso, URL peligrosa} |
 
La clasificación se realiza como `Malicious` cuando el score es mayor o igual a 70.
 
---
 
### CP-US03-02
 
**Tipo:** Flujo alternativo
 
**Entrada:**
 
Correo con un score de riesgo de `10` y sin razones de riesgo: `[]`
 
**Procedimiento:**
 
Se envía la información al endpoint `/risk-classification` para realizar la clasificación.
 
**Resultado esperado:**
 
El sistema debe clasificar el correo como `Safe`. La respuesta esperada es:
 
```text
score: 10
category: Safe
```
 
con una lista de razones vacía.
 
**Resultado obtenido:**
 
Prueba exitosa.
 
El sistema clasifica los correos con un score inferior a 40 como `Safe`.
 
---
 
### CP-US03-03
 
**Tipo:** Flujo alternativo
 
**Entrada:**
 
Correo con un score de riesgo de `50` y una razón asociada: `Palabra sospechosa`
 
**Procedimiento:**
 
Se envía la información al endpoint `/risk-classification` para realizar la clasificación.
 
**Resultado esperado:**
 
El sistema debe clasificar el correo como `Suspicious`. La respuesta esperada es:
 
```text
score: 50
category: Suspicious
```
 
junto con la razón recibida.
 
**Resultado obtenido:**
 
Prueba exitosa.
 
La prueba realizada mediante el endpoint devolvió:
 
| score | category | reasons |
|---|---|---|
| 50 | Suspicious | {Palabra sospechosa} |
 
El sistema clasifica los correos con un score entre 40 y 69 como `Suspicious`.
 
---
 
## US-05 Cuarentena simulada
 
### CP-US05-01
 
**Tipo:** Happy Path
 
**Entrada:**
 
Correo previamente clasificado como `Malicious`.
 
**Procedimiento:**
 
Se intenta enviar el correo clasificado como malicioso al mecanismo de cuarentena simulada.
 
**Resultado esperado:**
 
El correo debe ser enviado a la cuarentena simulada para evitar que continúe su flujo normal.
 
**Resultado obtenido:**
 
Pendiente de implementación y ejecución.
 
---
 
### CP-US05-02
 
**Tipo:** Flujo alternativo
 
**Entrada:**
 
Correo previamente clasificado como `Safe`.
 
**Procedimiento:**
 
Se intenta procesar el correo mediante el mecanismo de cuarentena simulada.
 
**Resultado esperado:**
 
El correo no debe ser enviado a la cuarentena, ya que fue clasificado como seguro.
 
**Resultado obtenido:**
 
Pendiente de implementación y ejecución.
 
---
 
# Ejecución de pruebas y reporte de errores
 
## Evidencias
 
<img width="943" height="238" alt="image" src="https://github.com/user-attachments/assets/0c18c314-a167-46ee-8f0f-655bf751c5d7" />
<img width="1136" height="235" alt="image" src="https://github.com/user-attachments/assets/0b59c847-7da4-4dff-b21b-cb54f3d9d093" />


---
 
## Reporte de errores
 
En caso de encontrar comportamientos inesperados se registrarán mediante Issues con etiqueta:
 
```
bug
```
 
Formato:
 
```
BUG-ID
 
Descripción:
 
Pasos para reproducir:
 
Resultado esperado:
 
Resultado obtenido:
 
Evidencia:
```
 
---
 
# Calidad del software
 # Estándares de nombramiento
 
Para mantener consistencia, legibilidad y facilitar el mantenimiento del código se utilizarán estándares definidos por la comunidad para el desarrollo con TypeScript y Next.js.
 
---
 
## TypeScript
 
### Variables y funciones
 
Se utilizará **camelCase** para nombrar variables, funciones y métodos.
 
Ejemplos:
 
```
riskScore
emailData
analysisResult
calculateRiskScore()
analyzeEmail()
```
 
---
 
### Componentes
 
Los componentes desarrollados con React dentro de Next.js utilizarán **PascalCase**.
 
Ejemplos:
 
```
EmailAnalyzer
RiskComponent
DashboardCard
QuarantineTable
```
 
Los archivos de componentes utilizarán la extensión:
 
```
.tsx
```
 
Ejemplo:
 
```
EmailAnalyzer.tsx
RiskCard.tsx
```
 
---
 
### Interfaces y tipos
 
Las interfaces y tipos utilizarán **PascalCase** debido a que representan estructuras de datos.
 
Ejemplos:
 
```typescript
interface EmailAnalysis {
 
}
 
interface User {
 
}
 
type RiskLevel = {
 
}
```
 
---
 
### Constantes
 
Las constantes globales utilizarán **UPPER_SNAKE_CASE**.
 
Ejemplos:
 
```
MAX_RISK_SCORE
DEFAULT_THRESHOLD
API_TIMEOUT
```
 
---
 
## Next.js
 
### Organización de archivos
 
La estructura del proyecto seguirá una organización basada en responsabilidades.
 
Ejemplo:
 
```
src/
 ├── app/
 ├── components/
 ├── services/
 ├── types/
 ├── utils/
 └── database/
```
 
---
 
### Rutas
 
Las rutas dentro de la aplicación utilizarán nombres en minúscula y separados por guiones.
 
Ejemplos:
 
```
/dashboard
/analyze-email
/quarantine
```
 
---
 
### Servicios
 
Los servicios utilizarán camelCase y nombres relacionados con la funcionalidad que realizan.
 
Ejemplos:
 
```
emailService.ts
analysisService.ts
userService.ts
```
 
---
 
## Motor de análisis
 
### Rule-Based Risk Engine (TypeScript)
 
El motor de análisis seguirá las mismas convenciones utilizadas en TypeScript.
 
---
 
### Clases
 
Las clases utilizarán PascalCase.
 
Ejemplos:
 
```
EmailAnalyzer
RiskClassifier
RiskEngine
```
 
---
 
### Métodos
 
Los métodos utilizarán camelCase.
 
Ejemplos:
 
```
analyzeEmail()
calculateRiskScore()
classifyRisk()
```
 
---
 
### Variables del análisis
 
Las variables utilizarán camelCase.
 
Ejemplos:
 
```
riskScore
suspiciousIndicators
analysisResult
emailFeatures
```
 
---
 
## Base de datos
 
### PostgreSQL
 
Las tablas y columnas seguirán la convención **snake_case** para mantener consistencia en la base de datos.
 
---
 
### Tablas
 
Las tablas utilizarán nombres descriptivos en plural.
 
Ejemplos:
 
```
users
emails
email_analysis
quarantine_records
```
 
---
 
### Columnas
 
Las columnas utilizarán snake_case.
 
Ejemplos:
 
```
user_id
email_address
risk_score
created_at
```
 
---
 
### Llaves
 
Las llaves primarias utilizarán:
 
```
id
```
 
Las llaves foráneas utilizarán:
 
```
nombre_tabla_id
```
 
Ejemplos:
 
```
user_id
email_id
```
 
---
 
## Git
 
### Ramas
 
Se utilizará GitHub Flow para organizar el desarrollo.
 
Formato:
 
```
feature/nombre-funcionalidad
bugfix/nombre-error
hotfix/nombre-cambio
```
 
Ejemplos:
 
```
feature/email-analysis
feature/user-login
bugfix/risk-calculation
```
 
---
 
### Commits
 
Los mensajes de commit seguirán una estructura basada en Conventional Commits.
 
Formato:
 
```
tipo: descripción
```
 
Tipos utilizados:
 
```
feat:
fix:
docs:
refactor:
test:
chore:
```
 
Ejemplos:
 
```
feat: implement email analysis module
fix: correct risk score calculation
docs: update sprint documentation
```

---
 
# Extras
 
# Estrategia Git
 
Se utilizará GitHub Flow.
 
Estructura:
 
```
main
 |
 └── feature/nombre-funcionalidad
 |
 pull request
 |
 merge
```
 
Ventajas:
 
- Facilita revisión.
- Mantiene rama principal estable.
- Permite trabajo colaborativo.
---
 
# Integración continua
 
Se implementará un pipeline que valide:
 
- Instalación de dependencias.
- Ejecución de pruebas.
- Análisis estático.
---
 
# Desarrollo de código
 
# Cumplimiento funcional
 
Durante el Sprint 1 se implementan:
 
| Funcionalidad       | Estado     |
| -------------------- | ---------- |
| Carga de correos    | Completado |
| Análisis inicial    | Completado |
| Clasificación       | Completado |
| Cuarentena simulada | Completado |
 
---
 
# Gestión técnica del desarrollo
 
El proyecto utiliza GitHub para:
 
- Control de versiones.
- Gestión del backlog.
- Seguimiento de tareas.
- Revisión mediante Pull Requests.
Organización:
 
```
frontend/
backend/
database/
tests/
docs/
```
 
---
 
# Sustentación
 
# Video Sprint 1
 
En esta sección se adjunta la evidencia correspondiente a la Sprint Review.
 
Video: https://youtu.be/1JIkyDkLA0Y?si=EaUQtOJq8Q7XwLVI
 
--- 

# Acta de Review 

## 1. Información de la reunión

**Tipo de reunión:** Sprint Review
**Proyecto:** MailWatch
**Repositorio:** MailWatch_P2
**Fecha:** 10 de septiembre de 2026
**Modalidad:** Reunión con el usuario
**Objetivo:** Revisar los requisitos implementados durante el Sprint 1 y presentar los requisitos planificados para el Sprint 2, verificando su funcionamiento, apariencia y alcance.

---

## 2. Objetivo de la reunión

La reunión tuvo como propósito realizar una revisión de los avances del proyecto, mostrando al usuario las funcionalidades implementadas durante el Sprint 1 y explicando cómo se visualizan y cómo funcionan dentro de la aplicación.

Posteriormente, se presentaron los requisitos funcionales que serán desarrollados durante el Sprint 2, explicando su propósito, comportamiento esperado y la forma en que se integrarán con las funcionalidades existentes.

La reunión permitió recibir retroalimentación del usuario y verificar que el desarrollo realizado y el plan de trabajo del siguiente sprint estén alineados con las necesidades del proyecto.

---

## 3. Temas tratados

### 3.1 Revisión del Sprint 1

Se realizó una demostración de los requisitos funcionales desarrollados durante el Sprint 1.

Durante la demostración se revisó:

* La apariencia general de la aplicación.
* La navegación entre las diferentes secciones.
* El funcionamiento de las funcionalidades implementadas.
* El flujo que debe seguir el usuario para utilizar las funcionalidades.
* La forma en que el sistema presenta la información.
* La interacción del usuario con las funcionalidades desarrolladas.
* La relación entre los requisitos definidos y su implementación dentro del sistema.

Se explicó al usuario cómo utilizar las funcionalidades disponibles y se verificó que el comportamiento observado correspondiera con lo definido en los requisitos.

---

### 3.2 Presentación de los requisitos del Sprint 2

Después de revisar el Sprint 1, se presentaron los requisitos funcionales que serán abordados durante el Sprint 2.

Los requisitos revisados fueron:

#### US-04 — Explicación de la clasificación

Se explicó que el sistema permitirá al usuario conocer las razones por las cuales un correo fue clasificado como peligroso.

La funcionalidad contempla mostrar información como:

* Razones de la clasificación.
* Indicadores detectados.
* Puntaje o nivel de riesgo.

El objetivo es que el usuario pueda comprender la decisión tomada por el sistema y no solamente recibir una clasificación sin explicación.

---

#### US-06 — Configuración del nivel de sensibilidad

Se presentó la funcionalidad que permitirá configurar el nivel de protección del sistema.

Se contemplan los niveles:

* **Estándar**
* **Estricto**

Se explicó que la configuración seleccionada deberá guardarse y posteriormente ser utilizada por el sistema durante el análisis de los correos.

---

#### US-07 — Administración de cuarentena

Se explicó el funcionamiento esperado de la sección de cuarentena.

El usuario podrá gestionar los correos que hayan sido enviados a cuarentena mediante diferentes acciones:

* Revisar los detalles del correo.
* Liberar un correo.
* Eliminar un correo.

Se explicó que esta funcionalidad permitirá al usuario tomar una decisión sobre los correos que el sistema haya identificado como potencialmente peligrosos.

---

#### US-13 — Registro de usuario

Se revisó el requisito relacionado con la creación de cuentas de usuario.

Se explicó el flujo esperado:

1. El usuario ingresa sus datos.
2. El sistema valida la información.
3. Si los datos son correctos, se crea la cuenta.
4. Si el correo ya se encuentra registrado, el sistema debe informar la situación y evitar la creación de una cuenta duplicada.

Este requisito se encuentra actualmente implementado.

---

#### US-14 — Inicio de sesión

Finalmente, se presentó el requisito correspondiente al inicio de sesión.

Se explicó que los usuarios registrados podrán ingresar al sistema mediante sus credenciales.

El sistema deberá:

* Permitir el acceso cuando las credenciales sean correctas.
* Rechazar el acceso cuando las credenciales sean incorrectas.
* Proteger el acceso a las funcionalidades que requieran autenticación.

---

## 4. Retroalimentación del usuario

Durante la reunión se revisaron tanto los requisitos implementados como los requisitos que serán desarrollados.

La demostración permitió validar visualmente el estado actual de la aplicación y explicar al usuario el comportamiento de las funcionalidades.

La retroalimentación obtenida será considerada durante el desarrollo del Sprint 2, especialmente en aspectos relacionados con:

* Claridad de la información presentada.
* Facilidad de uso.
* Flujo de navegación.
* Comprensión de las clasificaciones realizadas por el sistema.
* Gestión de los correos enviados a cuarentena.
* Configuración del nivel de protección.
* Acceso y gestión de usuarios.

---

## 5. Acuerdos

Como resultado de la reunión se establecieron los siguientes puntos:

1. Se continuará trabajando sobre los requisitos definidos para el Sprint 2.
2. Las funcionalidades del Sprint 2 deberán mantener coherencia con las funcionalidades desarrolladas durante el Sprint 1.
3. La explicación de las clasificaciones deberá ser comprensible para el usuario.
4. La configuración del nivel de sensibilidad deberá afectar realmente el comportamiento del análisis.
5. La sección de cuarentena deberá permitir administrar los correos de acuerdo con las acciones definidas en el requisito.
6. Las funcionalidades relacionadas con usuarios deberán mantener un flujo claro de registro e inicio de sesión.
7. Se realizará una nueva revisión de las funcionalidades desarrolladas al finalizar el Sprint 2.

---

## 6. Conclusiones

La reunión permitió realizar una revisión del estado actual del proyecto, mostrando al usuario las funcionalidades correspondientes al Sprint 1 y explicando su funcionamiento dentro de la aplicación.

También se presentaron los requisitos funcionales que serán desarrollados durante el Sprint 2, definiendo con mayor claridad el comportamiento esperado de cada funcionalidad.

Con esta revisión se estableció una base común entre el equipo de desarrollo y el usuario para continuar con el desarrollo del proyecto, teniendo como referencia los requisitos definidos en el backlog y la retroalimentación obtenida durante la reunión.

El equipo continuará con la implementación de los requisitos del Sprint 2 y posteriormente realizará una nueva revisión para validar las funcionalidades desarrolladas.
 