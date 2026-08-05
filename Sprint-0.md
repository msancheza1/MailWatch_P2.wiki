# Proyecto Integrador II — Sprint 0

## Sección 1. Generalidades del proyecto

### 1.1 Descripción del problema y de la solución software

#### Problemática

El correo electrónico continúa siendo uno de los principales medios utilizados para realizar ataques de phishing, distribuir malware, ejecutar fraudes y suplantar la identidad de personas u organizaciones.

Aunque proveedores como Gmail incorporan filtros de seguridad y detección de spam, algunos mensajes fraudulentos pueden superar estos mecanismos o presentarse de una manera suficientemente convincente para engañar al usuario. Los atacantes pueden utilizar logotipos, nombres de empresas, lenguaje profesional, dominios similares y mensajes de urgencia para inducir a las personas a abrir archivos, ingresar contraseñas, entregar información confidencial o realizar pagos.

Una parte importante de los usuarios no cuenta con los conocimientos técnicos necesarios para verificar la autenticidad del remitente, analizar enlaces, reconocer dominios sospechosos, interpretar mecanismos como SPF, DKIM y DMARC o identificar patrones de ingeniería social.

Esta situación puede provocar:

- Robo de credenciales.
- Pérdida de información personal o empresarial.
- Accesos no autorizados a cuentas.
- Fraudes y pérdidas económicas.
- Instalación de software malicioso.
- Suplantación de identidad.

#### Solución propuesta

**MailWatch** es una aplicación para desktop que se integra con la cuenta de correo electrónico del usuario y analiza automáticamente los mensajes entrantes.

Para el producto mínimo viable del semestre, la aplicación se conectará exclusivamente con Gmail mediante Gmail API y OAuth 2.0.

MailWatch analizará diferentes elementos del correo, entre ellos:

- Dirección y dominio del remitente.
- Nombre mostrado por el remitente.
- Asunto y contenido textual.
- Enlaces incluidos en el mensaje.
- Información básica de los archivos adjuntos.
- Patrones de urgencia, amenaza, recompensa o solicitud de información.
- Indicadores de autenticación disponibles.
- Reputación de dominios y direcciones URL.

A partir de estos datos, el sistema calculará un puntaje de riesgo y clasificará cada correo como:

- **Seguro.**
- **Sospechoso.**
- **Potencialmente malicioso.**

Además, el sistema explicará de manera comprensible los principales factores que influyeron en la clasificación.

Cuando un correo presente un nivel de riesgo elevado, MailWatch podrá moverlo a una etiqueta o carpeta de cuarentena para que el usuario lo revise antes de interactuar con enlaces o archivos.

#### Alcance del semestre — MVP

El producto mínimo viable incluirá:

- Registro e inicio de sesión en MailWatch.
- Integración con una cuenta de Gmail mediante OAuth 2.0.
- Consulta de mensajes mediante Gmail API.
- Análisis automático de correos entrantes.
- Extracción de remitente, dominio, asunto, contenido, enlaces y metadatos.
- Cálculo de un puntaje de riesgo.
- Clasificación en seguro, sospechoso o potencialmente malicioso.
- Explicación del motivo de la clasificación.
- Generación de alertas.
- Creación o uso de una etiqueta de cuarentena.
- Movimiento de mensajes de alto riesgo a cuarentena.
- Registro de la decisión final del usuario.
- Panel básico de métricas para el administrador.

#### Funcionalidades fuera del alcance del MVP

Las siguientes funciones se contemplan como expansiones futuras:

- Integración con Outlook.
- Aplicación móvil nativa.
- Eliminación automática definitiva de mensajes.
- Protección de múltiples cuentas y proveedores.
- Panel empresarial para PYMES.
- Facturación y pagos.
- Planes freemium y suscripciones.
- Clasificación de correos por productividad o importancia.
- Análisis avanzado de todos los archivos adjuntos.
- Respuestas automáticas.
- Extensiones para navegadores.

---

### 1.2 Personas y roles del proyecto

| Nombre | Correo institucional | Foto | Rol Scrum | Responsabilidad técnica |
|---|---|---|---|---|
| Milena Araque | maraque2010@gmail.com| Por agregar | Product Owner | Define la visión del producto, prioriza el backlog y valida los incrementos. |
| Mariana Sanchez | msancheza8@eafit.edu.co | Por agregar | Scrum Master | Facilita el proceso Scrum, coordina las ceremonias y ayuda a eliminar impedimentos. |
| Samuel Moncada  |  | Por agregar | Development Team | Desarrollo backend e integración con Gmail API. |
| Helen Yanes | hyanesd@eafit.edu.co | Por agregar | Development Team | Desarrollo frontend y experiencia de usuario. |
| Juan Esteban Martínez | jemartineb@eafit.edu.co | Por agregar | Development Team | Desarrollo frontend y experiencia de usuario. |
| Juan Jose Osorio | jjosorioa3@eafit.edu.co| Por agregar | Development Team | Desarrollo del motor de clasificación, procesamiento de datos e inteligencia artificial. |

---

### 1.3 Público objetivo y contexto

#### Público objetivo principal del MVP

El MVP estará dirigido principalmente a usuarios individuales de Gmail que no poseen conocimientos especializados en ciberseguridad y necesitan apoyo para identificar correos potencialmente fraudulentos.

Se priorizan los siguientes segmentos:

1. **Estudiantes universitarios:** expuestos a falsas becas, prácticas, convocatorias, ofertas laborales y mensajes institucionales fraudulentos.

2. **Profesionales independientes:** reciben contratos, facturas, comprobantes de pago, documentos y enlaces enviados por clientes.

3. **Creadores de contenido:** reciben propuestas comerciales, colaboraciones, archivos y enlaces de remitentes desconocidos.

4. **Usuarios que realizan trámites digitales:** utilizan el correo para operaciones financieras, laborales, académicas o personales.

5. **Pequeñas y medianas empresas (PYMES):** Empresas que no cuentan con un departamento especializado en ciberseguridad y necesitan proteger múltiples cuentas de correo con una solución económica.


#### Sistemas externos con los que interactúa

| Sistema o servicio | Función |
|---|---|
| Gmail API | Consultar mensajes, obtener metadatos y modificar etiquetas. |
| OAuth 2.0 | Autorizar el acceso a Gmail sin almacenar la contraseña del usuario. |
| Servicio de reputación de dominios o URL | Consultar si un enlace o dominio presenta reportes de riesgo. |
| Motor de clasificación | Calcular el puntaje de riesgo y asignar una categoría. |
| Base de datos | Almacenar usuarios, configuraciones, resultados e historial. |
| Interfaz web | Mostrar alertas, explicaciones, historial y cuarentena. |


#### Diagrama de contexto

```mermaid
flowchart LR

    U["Usuario"]
    MW["MailWatch"]
    GMAIL["Gmail API"]
    REP["Servicio de 
reputación de URLs"]
    IA["Motor de clasificación"]
    DB[("Base de datos")]

    U -->|"Conecta su cuenta"| MW
    U -->|"Consulta correos, alertas
 e historial"| MW
    U -->|"Gestiona la cuarentena"| MW

    MW -->|"Consulta correos 
autorizados"| GMAIL
    GMAIL -->|"Devuelve mensajes 
y metadatos"| MW

    MW -->|"Consulta enlaces 
y dominios"| REP
    REP -->|"Devuelve indicadores 
de riesgo"| MW

    MW -->|"Envía datos del correo"| IA
    IA -->|"Devuelve clasificación
 y explicación"| MW

    MW -->|"Guarda resultados 
y preferencias"| DB
    DB -->|"Devuelve historial 
y configuración"| MW
```
---

### 1.4 Descripción del proceso de interacción

#### Flujo del usuario final

1. El usuario ingresa a MailWatch.
2. Inicia sesión en la aplicación.
3. Conecta su cuenta de Gmail mediante OAuth 2.0.
4. Autoriza los permisos solicitados.
5. MailWatch consulta los mensajes autorizados mediante Gmail API.
6. El sistema extrae información como remitente, dominio, asunto, contenido, enlaces y metadatos.
7. El motor de análisis evalúa los indicadores de riesgo.
8. El sistema calcula un puntaje y clasifica el correo como seguro, sospechoso o potencialmente malicioso.
9. El resultado y la explicación se almacenan en el historial.
10. El usuario puede ingresar a la interfaz para revisar:
    - Correos analizados.
    - Alertas generadas.
    - Motivos de la clasificación.
    - Mensajes enviados a cuarentena.
    - Métricas básicas de su cuenta.
11. El usuario puede marcar un correo como seguro, mantenerlo en cuarentena, restaurarlo o eliminarlo.
12. La decisión del usuario se registra como retroalimentación para evaluar la precisión del sistema.

#### Diagrama del flujo del usuario

~~~mermaid
flowchart TD
    A[Usuario inicia sesión] --> B[Conecta su cuenta de Gmail]
    B --> C[OAuth solicita autorización]
    C --> D{¿Permisos concedidos?}

    D -->|No| E[Se informa que no es posible analizar correos]
    D -->|Sí| F[MailWatch consulta mensajes autorizados]

    F --> G[Extrae remitente, dominio, asunto, contenido y enlaces]
    G --> H[Aplica reglas y consulta reputación]
    H --> I[Calcula el puntaje de riesgo]
    I --> J{Clasificación}

    J -->|Seguro| K[El correo permanece sin cambios]
    J -->|Sospechoso| L[Se genera una alerta]
    J -->|Alto riesgo| M[Se mueve a cuarentena]

    K --> N[Resultado disponible en el historial]
    L --> N
    M --> N

    N --> O[Usuario revisa la explicación]
    O --> P{Decisión del usuario}

    P -->|Marcar como seguro| Q[Se registra un posible falso positivo]
    P -->|Mantener en cuarentena| R[El correo continúa aislado]
    P -->|Eliminar| S[Se ejecuta la acción autorizada]
~~~

---

### 1.5 Glosario de términos

| Término | Definición |
|---|---|
| Phishing | Técnica de ingeniería social que busca engañar al usuario para obtener información, credenciales o dinero. |
| Malware | Software diseñado para realizar acciones dañinas o no autorizadas. |
| Suplantación de identidad | Acción de hacerse pasar por una persona, empresa o servicio legítimo. |
| Spoofing | Falsificación de datos como el remitente, dominio o dirección de origen. |
| Cuarentena | Espacio o etiqueta donde se aíslan mensajes considerados de alto riesgo. |
| Falso positivo | Correo legítimo clasificado incorrectamente como sospechoso o malicioso. |
| Falso negativo | Correo malicioso clasificado incorrectamente como seguro. |
| SPF | Mecanismo que permite indicar qué servidores están autorizados para enviar correos en nombre de un dominio. |
| DKIM | Mecanismo de firma que ayuda a verificar la integridad y procedencia de un correo. |
| DMARC | Política que utiliza los resultados de SPF y DKIM para determinar el tratamiento de mensajes no autenticados. |
| OAuth 2.0 | Protocolo de autorización que permite conceder acceso limitado sin entregar directamente la contraseña. |
| Gmail API | Interfaz que permite a una aplicación autorizada consultar y gestionar información de Gmail. |
| Puntaje de riesgo | Valor numérico que representa el nivel estimado de riesgo de un correo. |
| Modelo de clasificación | Componente que asigna una categoría al correo a partir de las características analizadas. |
| Reputación de dominio | Evaluación basada en antecedentes, reportes y comportamiento asociado con un dominio. |
| MVP | Versión mínima del producto que permite validar sus funciones principales y su propuesta de valor. |
| API | Conjunto de mecanismos que permite la comunicación entre aplicaciones. |
---

# Sección 2. Determinación de necesidades

## 2.1 Requisitos Funcionales

### Técnicas de elicitación utilizadas

| Técnica | Para qué sirve en MailWatch | Con quién se aplica |
|---|---|---|
| Encuesta | Medir frecuencia de exposición a phishing, confianza en filtros actuales y disposición a usar/pagar por la app | Muestra de usuarios potenciales |
| Análisis de documentos y benchmarking | Revisar cómo comunican el riesgo herramientas existentes y dimensionar el problema con fuentes oficiales | Documentación pública, reportes de ciberseguridad |
| Taller JAD con el equipo | Priorizar el alcance del MVP y resolver ambigüedades técnicas | Product Owner, Dev Backend, Dev IA |

### Registro del proceso de elicitación

| Técnica | Fecha | Participantes | Objetivo | Hallazgos clave | Evidencia |
|---|---|---|---|---|---|
| Encuesta | 02/08/2026 | 20 respuestas (95% 18-24 años, 80% estudiantes) | Cuantificar exposición al phishing y validar interés/precio de MailWatch | 90% usaría la app; confianza en filtros actuales baja (2.35/5); 50% prefiere control configurable | Google Forms + resultados (ver detalle abajo) |
| Benchmarking | 30/07/2026| Equipo | Comparar funcionalidades, explicabilidad y precio de la competencia | Ningún competidor cubre bien usuario individual + explicabilidad | Tabla comparativa (ver detalle abajo) |
| Análisis de documentos | 29/07/2026 | Equipo | Dimensionar el problema y validar viabilidad técnica | Phishing es la modalidad #1 en Colombia; Gmail API permite cuarentena vía labels | Reportes ColCERT, Fortinet, docs Gmail API (ver detalle abajo) |
| Taller JAD | dd/mm/aaaa | Equipo completo | Priorizar RF y definir orden de sprints | RF-12 (Gmail) movido al último sprint | Acta / fotos del tablero |

---

### Evidencia — Encuesta

**Muestra:** 20 respuestas · **Canal:** [Google Forms](https://forms.gle/jyxB8YHH2P9DRjaY9)

**Perfil de los encuestados**

| Variable | Resultado |
|---|---|
| Edad | 95% entre 18-24 años, 5% entre 45-54 |
| Ocupación | 80% estudiantes, 10% empleados, 10% independientes/freelancers |
| Proveedor de correo | 65% Gmail, 25% Gmail + Outlook, 10% solo Outlook (90% usa Gmail) |
| Maneja información sensible por correo | 45% Sí |

**Resultados clave**

| Pregunta | Resultado |
|---|---|
| Frecuencia de correos sospechosos | 45% los recibe "varias veces al mes" o "varias veces por semana"; solo 15% dice "nunca" |
| Ha sido víctima de phishing | 25% confirma que sí, 20% no está seguro (45% no puede descartarlo) |
| Seguridad identificando un correo falso por sí mismo | Promedio 3.1/5 |
| Confianza en los filtros de Gmail/Outlook | Promedio 2.35/5 — confianza baja |
| ¿Usaría una app que explique por qué un correo es riesgoso? | 90% (60% "definitivamente" + 30% "probablemente sí") |
| Preferencia de acción | 50% ambas opciones configurables, 35% bloqueo automático, 15% solo alerta |
| Comodidad dando acceso de lectura a Gmail | Promedio 3.15/5 |
| Disposición a pagar | 60% pagaría (35% entre $10.000-$30.000 COP/mes, 25% menos de $10.000); 40% no pagaría |

**Hallazgos clave**
1. El problema es frecuente en la muestra: 45% recibe correos sospechosos al menos varias veces al mes, y 45% no puede descartar haber sido víctima de phishing.
2. Hay una brecha de confianza clara en los filtros actuales (2.35/5) frente a una autoconfianza solo media del usuario (3.1/5), lo que valida la necesidad de MailWatch.
3. La intención de adopción es muy alta (90%), señal de interés genuino.
4. La configurabilidad es la preferencia dominante (50%), lo que respalda RF-06 (umbral de sensibilidad/cuarentena) como requisito de alto valor.
5. El acceso a Gmail no genera rechazo fuerte (3.15/5), aunque conviene comunicar bien qué permisos (scopes) se piden y por qué.
6. El 60% pagaría, mayoritariamente en el rango bajo, lo que sugiere que un modelo freemium podría ser más realista que uno 100% de pago desde el inicio.

> **Nota:** la muestra está concentrada en estudiantes de 18-24 años (95%), representando bien al "usuario final joven", pero no permite generalizar aún sobre el segmento power user (freelancers, contadores, abogados).

---

### Evidencia — Benchmarking

**Objetivo:** identificar qué funcionalidades, mecánicas de clasificación y modelos de precio ya existen en el mercado, para definir el diferenciador de MailWatch.

**Metodología:** revisión de sitios oficiales, documentación pública y reseñas verificadas de tres soluciones con enfoque distinto (empresarial, personal/consumo y enterprise avanzado), evaluando los mismos criterios en cada una.

| Criterio | INKY | Guardio | Check Point Harmony Email & Collaboration |
|---|---|---|---|
| Detección | IA generativa + computer vision para impersonación de marca; escaneo de códigos QR | IA para bloquear páginas de phishing, notificaciones falsas y extensiones maliciosas | IA/ML integrada al ecosistema Check Point, con sandboxing para amenazas de día cero |
| Explicabilidad | Banners de color que "coachean" al usuario en tiempo real | Etiqueta genérica de "flagged", sin desglose del motivo | Panel para administradores; no pensado para el usuario final |
| Acción sobre el correo | Cuarentena / bloqueo, control total del administrador | Bloqueo de páginas/redirecciones; revisión de correo limitada | Cuarentena, sandboxing, bloqueo antes de llegar a la bandeja |
| Público objetivo | Empresas (mínimo 10 licencias) | Usuario individual / familias | Empresas medianas y grandes |
| Precio | Desde ~USD 3.44/licencia/mes | Desde ~USD 14.99/mes (individual) | Sin precio público; licenciamiento por usuario, orientado a grandes volúmenes |
| Complejidad de despliegue | Requiere administrador de TI, integración a nivel de dominio | Instalación simple (extensión), pensada para no-técnicos | Requiere integración organizacional con M365/Google Workspace |

**Hallazgos clave**
1. Ninguna de las tres soluciones está diseñada para un usuario individual de Gmail sin conocimientos técnicos que quiera entender, en lenguaje simple, por qué un correo es peligroso.
2. Las soluciones empresariales (INKY, Check Point) exigen mínimos de licencias o integración a nivel de dominio, inviables para un usuario que solo quiere proteger su propia cuenta.
3. Guardio, que sí apunta al usuario individual, prioriza la navegación web sobre el análisis profundo del contenido del correo.
4. **Conclusión:** MailWatch se diferencia por combinar alcance individual sin fricción de despliegue + explicación en lenguaje natural de la clasificación.

---

### Evidencia — Análisis de documentos

**A. Dimensionamiento del problema**

| Fuente | Hallazgo relevante |
|---|---|
| Centro Cibernético Policial / ColCERT — *Tendencias de Amenazas Cibernéticas 2025* | Las modalidades más comunes de delito informático en Colombia son el phishing (835 registros) y el uso no autorizado de cuentas de correo (784 casos). |
| ColCERT (2025-2026) | Colombia pasó de 1.427 incidentes cibernéticos en 2024 a 697 en 2025 (reducción de 48,84%), gracias a mayor cobertura de monitoreo — pero el phishing sigue siendo modalidad líder. |
| Fortinet — Reporte de Amenazas 2026 | Colombia registró 10,9 billones de intentos de ciberataque en 2025, entre los tres países más atacados de América Latina junto a Brasil y México. |
| Tecnoseguro — análisis de tendencias 2026 | Aumento de ataques sofisticados en Colombia que integran ingeniería social, robo de credenciales y herramientas de IA, incluyendo phishing avanzado con QR falsos. |

**B. Viabilidad técnica**

| Fuente | Hallazgo relevante |
|---|---|
| Google for Developers — Gmail API, *Manage labels* | Los labels tienen relación muchos-a-muchos con mensajes; la "cuarentena" se puede implementar como label personalizado sin mover físicamente el correo. |
| Google for Developers — `users.messages.modify` | Método POST que modifica los labels de un mensaje — es la operación que usaría MailWatch para mover un correo a cuarentena. |
| Google for Developers — Gmail API scopes | Se recomienda el scope más restringido posible; los usuarios otorgan acceso más fácilmente a scopes limitados y claramente descritos. |
| GmailApi (referencia técnica) | Existen scopes acotados (readonly, labels, modify) que permiten pedir solo lectura + etiquetado, reduciendo la fricción de OAuth. |

**Conclusión:** el correo sigue siendo uno de los vectores de ataque más frecuentes en Colombia, y la Gmail API permite implementar clasificación + cuarentena sin permisos invasivos, respaldando técnicamente el RF-12.

---

### Requisitos Funcionales

> Priorizados para construir primero el motor de análisis y la experiencia de usuario con datos de prueba, dejando la integración real con Gmail para el último sprint.

| ID | Requisito Funcional | Sprint sugerido |
|---|---|---|
| RF-01 | El sistema debe recibir/simular correos de entrada (dataset de prueba) para poder analizarlos sin depender aún de una cuenta real. | Sprint 1 |
| RF-02 | El sistema debe evaluar remitente, dominio, enlaces, adjuntos y contenido del mensaje para calcular un nivel de riesgo (risk score). | Sprint 1-2 |
| RF-03 | El sistema debe clasificar cada correo en una de tres categorías: seguro, sospechoso o malicioso. | Sprint 2 |
| RF-04 | El sistema debe mostrar al usuario una explicación en lenguaje natural de por qué se asignó esa clasificación. | Sprint 2 |
| RF-05 | El sistema debe permitir mover automáticamente los correos maliciosos a una carpeta de cuarentena (simulada). | Sprint 2-3 |
| RF-06 | El sistema debe permitir al usuario configurar el nivel de sensibilidad/umbral de cuarentena (modo estándar vs. estricto). | Sprint 3 |
| RF-07 | El sistema debe permitir al usuario revisar el historial de correos analizados y sus clasificaciones. | Sprint 3 |
| RF-08 | El sistema debe permitir al usuario marcar manualmente un correo como falso positivo o falso negativo. | Sprint 3 |
| RF-09 | El sistema debe notificar al usuario cuando se detecte un correo de alto riesgo. | Sprint 3-4 |
| RF-10 | El sistema debe permitir al administrador consultar métricas de desempeño del modelo (falsos positivos/negativos, volumen procesado). | Sprint 4 |
| RF-11 | El sistema debe permitir al administrador ajustar los umbrales del modelo de clasificación. | Sprint 4 |
| RF-12 | El sistema debe permitir al usuario conectar su cuenta real de Gmail mediante OAuth 2.0, sin almacenar su contraseña, reemplazando el dataset de prueba. | Último sprint |

---

## 2.2 Análisis de la competencia

| App | Empresa | Costo aproximado | Factor diferenciador de MailWatch |
|---|---|---|---|
| **INKY** | INKY Technology Corporation | Desde ~USD 3.44 por licencia al mes, mínimo 10 licencias | INKY exige mínimo 10 licencias y administración de TI. MailWatch está pensado para un solo usuario individual, sin contrato empresarial. |
| **Guardio** | Guardio Technologies Ltd. | Desde ~USD 14.99/mes (plan Individual); Duo y Family desde ~USD 22.99 y 34.99 | Guardio protege sobre todo la navegación web y de forma secundaria el correo, sin explicar en detalle por qué algo es riesgoso. MailWatch se enfoca 100% en el análisis explicable del correo. |
| **Check Point Harmony Email & Collaboration** (antes Avanan) | Check Point Software Technologies | Pricing no público; licenciamiento por usuario, orientado a grandes organizaciones | Solución empresarial compleja, pensada para departamentos de TI. MailWatch es ligero, personal y con explicaciones simples para usuarios sin conocimientos técnicos. |

**Factor diferenciador general:** las tres alternativas están orientadas principalmente a empresas (licenciamiento por volumen, administración centralizada). MailWatch se posiciona como una solución ligera y personal, con IA explicable, para el usuario final de Gmail.

---

# Sección 3. User Story Mapping y Backlog del Producto

## 3.1 User Story Maping

<img width="2560" height="1822" alt="image" src="https://github.com/user-attachments/assets/913710b6-a380-46dd-87eb-fb1c6927c6a2" />

## 3.2 Backlog

https://github.com/users/msancheza1/projects/6/views/1 

## 3.3 Sprint 1 Planing 

# Sprint 1 Planning

## Información general

**Sprint:** 1  
**Objetivo:** Implementar el flujo principal del sistema de detección de phishing, desde la recepción de correos de prueba hasta su análisis, clasificación y cuarentena automática.

**Duración:** 2 semanas *(ajusta según lo acordado por tu equipo).*

---

# US-01 - Receive simulated emails from the test dataset

## Historia de Usuario

**Como** sistema  
**quiero** recibir correos electrónicos desde un conjunto de datos de prueba  
**para** iniciar el proceso de análisis sin depender aún de una integración con Gmail.

### Tareas

- Crear el conjunto de correos de prueba.
- Diseñar la estructura del correo (remitente, asunto, cuerpo, enlaces y archivos).
- Implementar la carga de correos.
- Validar el formato de los datos.
- Realizar pruebas de carga.

### Criterios de aceptación

- El sistema carga correctamente todos los correos del dataset.
- Cada correo contiene la información necesaria para el análisis.
- No se presentan errores durante la carga.

### Estimación

**5 Story Points**

---

# US-02 - Analyze sender, domain, links, attachments and content

## Historia de Usuario

**Como** usuario  
**quiero** que el sistema analice los elementos principales del correo  
**para** identificar posibles indicadores de phishing.

### Tareas

- Analizar el remitente.
- Analizar el dominio.
- Extraer enlaces.
- Analizar archivos adjuntos.
- Analizar el contenido del correo.
- Consolidar los resultados del análisis.

### Criterios de aceptación

- El sistema identifica correctamente remitente y dominio.
- Se detectan los enlaces presentes.
- Los archivos adjuntos son analizados.
- Se genera un resultado de análisis para cada correo.

### Estimación

**8 Story Points**

---

# US-03 - Classify email as safe, suspicious or malicious

## Historia de Usuario

**Como** usuario  
**quiero** que el sistema clasifique automáticamente cada correo  
**para** conocer su nivel de riesgo.

### Tareas

- Implementar la lógica de clasificación.
- Definir reglas iniciales del modelo.
- Asignar una categoría al correo.
- Guardar el resultado.
- Realizar pruebas de clasificación.

### Criterios de aceptación

- Todos los correos reciben una clasificación.
- Solo existen tres categorías:
  - Safe
  - Suspicious
  - Malicious
- La clasificación queda almacenada correctamente.

### Estimación

**8 Story Points**

---

# US-05 - Auto-move malicious emails to quarantine folder

## Historia de Usuario

**Como** usuario  
**quiero** que los correos maliciosos sean enviados automáticamente a cuarentena  
**para** reducir el riesgo de abrirlos accidentalmente.

### Tareas

- Crear la carpeta de cuarentena.
- Implementar la lógica de movimiento.
- Verificar que únicamente los correos maliciosos sean movidos.
- Registrar la acción realizada.
- Realizar pruebas.

### Criterios de aceptación

- Solo los correos clasificados como "Malicious" son enviados a cuarentena.
- Los correos "Safe" y "Suspicious" permanecen disponibles.
- El movimiento queda registrado correctamente.

### Estimación

**5 Story Points**

---

# Resumen del Sprint

| Historia | Prioridad | Story Points |
|----------|-----------|--------------|
| US-01 | Alta | 5 |
| US-02 | Alta | 8 |
| US-03 | Alta | 8 |
| US-05 | Alta | 5 |

**Total estimado:** **26 Story Points**

---

## Objetivo del Sprint

Al finalizar el Sprint 1, el sistema será capaz de:

- Recibir correos electrónicos desde un dataset de prueba.
- Analizar remitente, dominio, enlaces, archivos adjuntos y contenido.
- Clasificar los correos en **Safe**, **Suspicious** o **Malicious**.
- Enviar automáticamente los correos maliciosos a una carpeta de cuarentena.

---

#Diseño de la Arquitectura

### Alcance del MVP de MailWatch

El MVP de MailWatch busca resolver la dificultad que tienen los usuarios para identificar correos electrónicos fraudulentos, intentos de phishing, mensajes sospechosos o posibles estafas. Actualmente, muchos correos maliciosos utilizan enlaces engañosos, remitentes falsificados, mensajes alarmantes o archivos adjuntos potencialmente peligrosos para obtener información personal, credenciales de acceso o datos financieros de los usuarios.

La primera versión de MailWatch permitirá conectar una cuenta de Gmail, consultar los correos autorizados y analizar diferentes elementos del mensaje, como el remitente, el asunto, el contenido, los enlaces y la información básica de los archivos adjuntos. A partir de este análisis, el sistema calculará un puntaje de riesgo y clasificará cada correo como seguro, sospechoso o potencialmente malicioso. Además, mostrará al usuario las razones principales que influyeron en la clasificación, facilitando la identificación de posibles amenazas.

### ¿Qué funcionalidades estarán incluidas en el MVP? 

El MVP incluirá las funcionalidades necesarias para validar el funcionamiento principal de MailWatch:

- Registro e inicio de sesión de los usuarios en la aplicación.
- Conexión de una cuenta de Gmail mediante OAuth 2.0.
- Consulta de correos electrónicos autorizados mediante Gmail API.
- Extracción de la información necesaria para analizar los mensajes.
- Identificación del remitente, asunto, contenido y fecha del correo.
- Identificación de enlaces presentes en el mensaje.
- Identificación del nombre, tipo, extensión y tamaño de los archivos adjuntos.
- Cálculo de un puntaje de riesgo para cada correo analizado.
- Clasificación de los correos como seguros, sospechosos o potencialmente maliciosos.
- Presentación de los factores que influyeron en la clasificación.
- Almacenamiento de los resultados obtenidos durante el análisis.
- Consulta de un historial básico de los correos previamente analizados.

Estas funcionalidades van a permitir validar el flujo principal del sistema como conectar una cuenta de correo, consultar los mensajes, analizarlos, clasificarlos y presentar los resultados al usuario.

### ¿Qué funcionalidades no estarán incluidas en el MVP?

En la primera versión de MailWatch no se incluirán las siguientes funcionalidades:

- Compatibilidad con proveedores de correo diferentes a Gmail, como Outlook, Yahoo Mail u otros servicios.
- Análisis profundo del contenido interno de los archivos adjuntos.
- Ejecución o apertura automática de archivos adjuntos.
- Eliminación automática de correos considerados maliciosos.
- Movimiento automático de correos a una carpeta de cuarentena.
- Gestión completa de correos en cuarentena.
- Aprendizaje automático basado en la retroalimentación de los usuarios.
- Entrenamiento automático del modelo de clasificación.
- Panel avanzado de métricas y estadísticas para administradores.
- Notificaciones mediante SMS, WhatsApp u otros medios externos.
- Aplicación móvil nativa.
- Funcionamiento sin conexión a internet.

Estas funcionalidades podrán incorporarse en versiones futuras.

# Dimensiones del sistema y requisitos no funcionales

## 1. Dimensiones del sistema

Las siguientes dimensiones corresponden al escenario esperado para el **MVP de MailWatch**. Estos valores son estimaciones iniciales y deberán validarse posteriormente mediante pruebas de rendimiento.

| Aspecto | Valor estimado |
|---|---:|
| Usuarios registrados | Hasta 500 |
| Usuarios activos simultáneamente | Hasta 50 |
| Cuentas de Gmail por usuario | 1 |
| Correos analizados por usuario al día | Hasta 100 |
| Correos analizados diariamente | Hasta 10.000 |
| Peticiones promedio | Entre 1 y 5 por segundo |
| Pico máximo de peticiones | Hasta 20 por segundo |
| Análisis simultáneos | Hasta 20 |
| Almacenamiento inicial | Entre 1 GB y 10 GB |
| Disponibilidad esperada | 95 % |

### 1.1 Tiempos esperados

| Operación | Tiempo máximo esperado |
|---|---:|
| Registro o inicio de sesión | 3 segundos |
| Carga de la pantalla principal | 5 segundos |
| Consulta inicial de correos | 10 segundos |
| Análisis individual de un correo | 5 segundos |
| Análisis de 50 correos | 60 segundos |
| Visualización de la clasificación | 3 segundos |
| Generación de una alerta | 5 segundos |
| Movimiento a cuarentena | 5 segundos |
| Consulta del panel administrativo | 5 segundos |

---

## 2. Requisitos no funcionales

| Código | Categoría | Requisito |
|---|---|---|
| RNF-01 | Seguridad | MailWatch no debe solicitar ni almacenar directamente la contraseña de Gmail. |
| RNF-02 | Seguridad | Los tokens de acceso deben almacenarse de forma segura. |
| RNF-03 | Privacidad | Solo se deben solicitar los permisos mínimos necesarios. |
| RNF-04 | Privacidad | El sistema debe informar al usuario qué información será procesada. |
| RNF-05 | Usabilidad | Las clasificaciones deben presentarse en un lenguaje comprensible. |
| RNF-06 | Rendimiento | El análisis debe ejecutarse en un tiempo razonable para el usuario. |
| RNF-07 | Disponibilidad | Los errores de servicios externos deben manejarse sin perder información crítica. |
| RNF-08 | Escalabilidad | La arquitectura debe permitir incorporar nuevos proveedores de correo en el futuro. |
| RNF-09 | Mantenibilidad | El motor de clasificación debe estar desacoplado de la interfaz y de Gmail API. |
---

## Modelado del dominio

<img width="692" height="469" alt="MailWatch" src="https://github.com/user-attachments/assets/37b55f74-c188-4057-9d95-519fda1df735" />

## Descripción de los componentes


A continuación se describen los componentes y subsistemas que conforman la arquitectura de MailWatch, junto con las tecnologías propuestas para su implementación.

| Componente | Descripción | Tecnología propuesta |
| ---------- | ----------- | --------------------- |
| **App de escritorio (Windows)** | Aplicación instalable que el usuario descarga una sola vez, conecta su cuenta de Gmail y corre en segundo plano, mostrando el historial, alertas y clasificación de correos sin requerir configuración adicional. | Electron + React (o WPF/.NET) |
| **Backend / API REST** | Orquesta el flujo completo del sistema: recibe las peticiones del cliente de escritorio, coordina la consulta a Gmail, el análisis de riesgo y el almacenamiento de resultados. | Node.js (NestJS) o FastAPI (Python) |
| **Servicio de autenticación OAuth 2.0** | Gestiona la conexión con Gmail sin almacenar la contraseña del usuario (RNF-01), solicitando únicamente los permisos mínimos necesarios (RNF-03). | Google OAuth 2.0 |
| **Conector Gmail API** | Consulta los mensajes autorizados, extrae remitente, dominio, asunto, contenido, enlaces y metadatos de adjuntos, y modifica etiquetas (labels) para futuras funcionalidades de cuarentena. | Gmail API |
| **Motor de clasificación (Risk Engine)** | Componente desacoplado de la interfaz y de Gmail API (RNF-09). Calcula el puntaje de riesgo, clasifica el mensaje como seguro, sospechoso o potencialmente malicioso, y genera la explicación en lenguaje natural. | Python (motor de reglas + modelo de clasificación) |
| **Servicio de reputación de URLs** | Consulta si un enlace o dominio presente en el correo cuenta con reportes de riesgo conocidos. | API de reputación de dominios/URLs |
| **Base de datos** | Almacena usuarios, tokens de acceso (de forma segura, RNF-02), resultados del análisis, historial y configuración de sensibilidad. | PostgreSQL / MongoDB |


---
## Diagrama de componentes del sistema


<img width="652" height="702" alt="diagrama_componentes_mailwatch_uml drawio" src="https://github.com/user-attachments/assets/785adf9f-7559-4811-943a-073310a21418" />


---
## Mockups 

https://www.figma.com/make/2TEXMBBM6BhMXqdoERoh3P/MailWatch-Dashboard-Design?fullscreen=1&t=cycRwTyYsI2mkU3Z-1&code-node-id=0-6

<img alt="Captura de pantalla 2026-08-04 a la(s) 7 53 36 p m" src="https://github.com/user-attachments/assets/46422112-2e24-4d59-abb8-68ee3841ed34" />

<img alt="Captura de pantalla 2026-08-04 a la(s) 7 53 50 p m" src="https://github.com/user-attachments/assets/075a39c2-8b10-47f6-bf3c-27f4659088df" />

<img alt="Captura de pantalla 2026-08-04 a la(s) 7 54 01 p m" src="https://github.com/user-attachments/assets/ee4ec7e0-b226-4485-b41c-79bc74c41cc8" />

<img alt="Captura de pantalla 2026-08-04 a la(s) 7 54 12 p m" src="https://github.com/user-attachments/assets/785e2a51-122d-4d00-ac58-cff8db830d62" />

https://www.figma.com/make/IoO20CKHLN9ayAMaat6s33/Gmail-con-integraci%C3%B3n-MailWatch?code-node-id=0-6&p=f&t=l2czbcla2extmjdU-0&fullscreen=1

<img alt="Captura de pantalla 2026-08-04 a la(s) 7 54 26 p m" src="https://github.com/user-attachments/assets/48e0a8b9-8d42-4b81-b431-5e8eaed00363" />
