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

**MailWatch** es una aplicación web que se integra con la cuenta de correo electrónico del usuario y analiza automáticamente los mensajes entrantes.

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
- Visualización del historial de análisis.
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
| Por completar | Por completar | Por agregar | Product Owner | Define la visión del producto, prioriza el backlog y valida los incrementos. |
| Por completar | Por completar | Por agregar | Scrum Master | Facilita el proceso Scrum, coordina las ceremonias y ayuda a eliminar impedimentos. |
| Por completar | Por completar | Por agregar | Development Team | Desarrollo backend e integración con Gmail API. |
| Por completar | Por completar | Por agregar | Development Team | Desarrollo frontend y experiencia de usuario. |
| Por completar | Por completar | Por agregar | Development Team | Desarrollo del motor de clasificación, procesamiento de datos e inteligencia artificial. |

> **Nota:** En Scrum, Backend, Frontend e Inteligencia Artificial no constituyen roles Scrum independientes. Estas denominaciones representan responsabilidades técnicas dentro del equipo de desarrollo.

---

### 1.3 Público objetivo y contexto

#### Público objetivo principal del MVP

El MVP estará dirigido principalmente a usuarios individuales de Gmail que no poseen conocimientos especializados en ciberseguridad y necesitan apoyo para identificar correos potencialmente fraudulentos.

Se priorizan los siguientes segmentos:

1. **Estudiantes universitarios:** expuestos a falsas becas, prácticas, convocatorias, ofertas laborales y mensajes institucionales fraudulentos.

2. **Profesionales independientes:** reciben contratos, facturas, comprobantes de pago, documentos y enlaces enviados por clientes.

3. **Creadores de contenido:** reciben propuestas comerciales, colaboraciones, archivos y enlaces de remitentes desconocidos.

4. **Usuarios que realizan trámites digitales:** utilizan el correo para operaciones financieras, laborales, académicas o personales.

5. **Personas con poca experiencia en seguridad digital:** tienen dificultades para identificar dominios falsificados, enlaces engañosos o mensajes de urgencia.

#### Segmentos futuros

En versiones posteriores, MailWatch podría orientarse a:

- Pequeñas y medianas empresas.
- Equipos de trabajo con múltiples cuentas.
- Profesionales que manejan información sensible.
- Usuarios de Outlook u otros proveedores.
- Organizaciones educativas.

Estos segmentos representan hipótesis comerciales que deberán validarse mediante entrevistas, encuestas y pruebas con usuarios.

#### Sistemas externos con los que interactúa

| Sistema o servicio | Función |
|---|---|
| Gmail API | Consultar mensajes, obtener metadatos y modificar etiquetas. |
| OAuth 2.0 | Autorizar el acceso a Gmail sin almacenar la contraseña del usuario. |
| Servicio de reputación de dominios o URL | Consultar si un enlace o dominio presenta reportes de riesgo. |
| Motor de clasificación | Calcular el puntaje de riesgo y asignar una categoría. |
| Base de datos | Almacenar usuarios, configuraciones, resultados e historial. |
| Interfaz web | Mostrar alertas, explicaciones, historial y cuarentena. |

Servicios como Google Safe Browsing o VirusTotal se consideran alternativas técnicas. Su uso dependerá de los costos, límites, licencias y condiciones aplicables.

#### Diagrama de contexto

~~~mermaid
flowchart LR
    UF[Usuario final]
    UA[Usuario avanzado]
    AD[Administrador]
    MW[MailWatch]
    GM[Gmail API]
    RP[Servicio de reputación de dominios y URLs]
    MC[Motor de clasificación]
    DB[(Base de datos)]

    UF -->|Conecta su cuenta y revisa alertas| MW
    UA -->|Configura reglas y revisa resultados| MW
    AD -->|Consulta métricas y errores| MW

    MW -->|Consulta mensajes y modifica etiquetas| GM
    MW -->|Consulta dominios y enlaces| RP
    MW -->|Solicita análisis y clasificación| MC
    MW -->|Guarda usuarios, resultados e historial| DB
~~~

---

### 1.4 Descripción del proceso de interacción

#### Flujo del usuario final

1. El usuario ingresa a MailWatch.
2. Inicia sesión en la aplicación.
3. Selecciona la opción para conectar su cuenta de Gmail.
4. El sistema solicita autorización mediante OAuth 2.0.
5. El usuario concede los permisos requeridos.
6. MailWatch consulta los mensajes autorizados mediante Gmail API.
7. El sistema extrae remitente, dominio, asunto, contenido, enlaces y metadatos.
8. El motor analiza los indicadores de riesgo.
9. El sistema calcula un puntaje.
10. El correo se clasifica como seguro, sospechoso o potencialmente malicioso.
11. El resultado y la explicación se almacenan.
12. El usuario consulta la clasificación desde la interfaz.
13. Si el riesgo es elevado, el mensaje puede moverse a cuarentena.
14. El usuario puede conservarlo, restaurarlo, marcarlo como seguro o eliminarlo.
15. La decisión del usuario se registra como retroalimentación.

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

#### Flujo del administrador

1. El administrador inicia sesión.
2. El sistema valida sus permisos.
3. Consulta el volumen de correos procesados.
4. Revisa la distribución de clasificaciones.
5. Analiza errores y reportes.
6. Consulta falsos positivos y falsos negativos.
7. Evalúa el rendimiento del motor de clasificación.
8. Propone ajustes en las reglas o en los umbrales.
9. Los cambios se prueban antes de aplicarse.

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