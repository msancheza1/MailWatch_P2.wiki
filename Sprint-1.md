# Proyecto Integrador II
 
# MailWatch
 
# Sprint 1
 
---
 
# Introducción
 
El presente documento contiene la documentación correspondiente al Sprint 1 del proyecto MailWatch.
 
Durante este sprint se inicia la implementación del producto software, desarrollando una primera versión funcional del MVP enfocada en el análisis inicial de correos electrónicos y la identificación de posibles amenazas asociadas a phishing.
 
El Sprint 1 busca validar la lógica principal del producto antes de realizar integraciones externas como Gmail API y servicios adicionales.
 
---
 
# Cambios planteados después de la Sprint Review Sprint 0
 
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
|Carga de correos mediante dataset|Sprint 1|
|Análisis de información del correo|Sprint 1|
|Detección de indicadores sospechosos|Sprint 1|
|Clasificación del riesgo|Sprint 1|
|Cuarentena simulada|Sprint 1|
 
## Funcionalidades futuras
 
|Funcionalidad|Sprint|
|-|-|
|Integración Gmail API|Sprint futuro|
|OAuth 2.0|Sprint futuro|
|Movimiento real de correos a Gmail|Sprint futuro|
 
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
 
### FastAPI + Python
 
Responsabilidades:
 
- Procesamiento de correos.
- Ejecución del análisis.
- Gestión de información.
---
 
## Motor de análisis
 
### Python
 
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
 
# 1.2 Análisis de mercado
 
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
 
# 1.3 Producto o servicio
 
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
 
# Sección 2. Casos de prueba
 
# 2.1 Diseño casos de prueba
 
Los casos de prueba fueron diseñados siguiendo la relación:
 
Historia de usuario → Criterio de aceptación → Caso de prueba
 
---
 
# US-01 Recepción de correos
 
## CP-US01-01
 
Tipo:
 
Happy Path
 
Entrada:
 
Dataset válido.
 
Resultado esperado:
 
Los correos son cargados correctamente.
 
---
 
## CP-US01-02
 
Tipo:
 
Flujo alternativo
 
Entrada:
 
Correo sin campos obligatorios.
 
Resultado esperado:
 
El sistema rechaza el registro.
 
---
 
# US-02 Análisis de correo
 
## CP-US02-01
 
Tipo:
 
Happy Path
 
Entrada:
 
Correo con remitente, dominio y URL.
 
Resultado esperado:
 
Sistema identifica indicadores.
 
---
 
## CP-US02-02
 
Tipo:
 
Flujo alternativo
 
Entrada:
 
Correo sin enlaces.
 
Resultado esperado:
 
Sistema continúa análisis correctamente.
 
---
 
# US-03 Clasificación
 
## CP-US03-01
 
Tipo:
 
Happy Path
 
Entrada:
 
Correo con múltiples indicadores.
 
Resultado esperado:
 
Clasificación Malicious.
 
---
 
## CP-US03-02
 
Tipo:
 
Flujo alternativo
 
Entrada:
 
Correo sin indicadores.
 
Resultado esperado:
 
Clasificación Safe.
 
---
 
# US-05 Cuarentena simulada
 
## CP-US05-01
 
Tipo:
 
Happy Path
 
Entrada:
 
Correo Malicious.
 
Resultado esperado:
 
Correo enviado a cuarentena simulada.
 
---
 
## CP-US05-02
 
Tipo:
 
Flujo alternativo
 
Entrada:
 
Correo Safe.
 
Resultado esperado:
 
Correo no enviado a cuarentena.
 
---
 
# 2.2 Ejecución de pruebas y reporte de errores
 
## Evidencias
 
Las evidencias de ejecución serán almacenadas mediante:
 
- Capturas de pantalla.
- Reportes de pruebas.
- Evidencias dentro de GitHub Issues.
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
 
# 2.3 Conexión HU-CA-CP
 
|Historia|Criterio aceptación|Caso prueba|
|-|-|-|
|US-01|CA-US01-01|CP-US01-01|
|US-01|CA-US01-02|CP-US01-02|
|US-02|CA-US02-01|CP-US02-01|
|US-02|CA-US02-02|CP-US02-02|
|US-03|CA-US03-01|CP-US03-01|
|US-03|CA-US03-02|CP-US03-02|
|US-05|CA-US05-01|CP-US05-01|
|US-05|CA-US05-02|CP-US05-02|
 
---
 
# Sección 3. Calidad del software
 
# 3.1 Estándares de nombramiento
 
Para mantener consistencia en el código se utilizarán estándares definidos por la comunidad.
 
## Python
 
PEP8
 
Ejemplo variables:
 
```python
risk_score
email_data
analysis_result
```
 
Clases:
 
```python
EmailAnalyzer
RiskClassifier
```
 
---
 
## TypeScript
 
Convenciones:
 
Componentes:
 
```
PascalCase
```
 
Variables:
 
```
camelCase
```
 
Ejemplo:
 
```typescript
emailAnalyzer
RiskComponent
```
 
---
 
# 3.2 Análisis estático de código
 
## Ruff
 
Herramienta utilizada para:
 
- Revisar errores.
- Detectar malas prácticas.
- Validar estilo.
---
 
## Black
 
Herramienta utilizada para:
 
- Formatear código automáticamente.
- Mantener consistencia.
---
 
# 3.3 Extras
 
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
 
# Sección 4. Desarrollo de código
 
# 4.1 Cumplimiento funcional
 
Durante el Sprint 1 se implementan:
 
| Funcionalidad       | Estado     |
| -------------------- | ---------- |
| Carga de correos    | Completado |
| Análisis inicial    | Completado |
| Clasificación       | Completado |
| Cuarentena simulada | Completado |
 
---
 
# 4.2 Gestión técnica del desarrollo
 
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
 
# Sección 5. Sustentación
 
# Video Sprint 1
 
En esta sección se adjunta la evidencia correspondiente a la Sprint Review.
 
Contenido del video:
 
- Sprint Goal.
- Avances realizados.
- Demostración del MVP.
- Historias completadas.
- Pendientes.
- Comentarios del cliente.
Video:
 
(Pegar enlace)
 
---
 
# Acta Sprint Review
 
Fecha:
 
Participantes:
 
## Resultados presentados
 
-
## Observaciones del cliente
 
-
## Compromisos siguientes sprint
 
-