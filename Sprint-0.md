Proyecto Integrador 2 — Sprint 0

## Sección 1. Generalidades del Proyecto
 
### 1.1 Descripción del problema y su solución software
 
**Problemática.** 
En Colombia, los ataques de phishing, malware y suplantación de identidad por correo electrónico son cada vez más frecuentes. Aunque proveedores como Gmail y Outlook incluyen filtros de seguridad, una parte importante de los correos fraudulentos logra llegar a la bandeja de entrada. La mayoría de los usuarios no tiene el conocimiento técnico para identificar estos intentos de fraude, lo que deriva en pérdidas económicas, robo de datos y accesos no autorizados a cuentas personales y empresariales.
 
**Solución propuesta.** 
MailWatch es una aplicación que se integra con el correo electrónico del usuario (por ejemplo, Gmail) y analiza automáticamente cada mensaje entrante usando inteligencia artificial. El sistema evalúa remitente, dominio, enlaces, adjuntos y contenido del mensaje para estimar un nivel de riesgo, clasifica el correo (seguro / sospechoso / malicioso), explica al usuario por qué se clasificó así, y —según configuración— puede mover el mensaje a una carpeta de cuarentena o bloquearlo antes de que se abra.
 
**Alcance del semestre (MVP):**
- Integración con una cuenta de correo (Gmail vía API).
- Análisis automático de correos entrantes.
- Clasificación en seguro / sospechoso / malicioso.
- Explicación del motivo de la clasificación.
- Carpeta de cuarentena para correos de alto riesgo.
- Interfaz para visualizar historial de análisis y alertas.

 
### 1.2 Personas y roles del proyecto
 
| Nombre | Correo institucional | Foto | Rol en el proyecto |
|---|---|---|---|
| | | | Product Owner |
|  |  |  | Scrum Master |
|  |  |  | Dev Backend |
| |  |  | Dev Frontend |
|  |  |  | Dev IA / Modelado |
 

 
### 1.3 Público objetivo y contexto
 
**Tipos de usuario:**
 
1. **Usuario final (persona natural):** cualquier persona con cuenta de Gmail que quiera protección adicional contra phishing, sin conocimientos técnicos de seguridad.
2. **Usuario avanzado / power user:** personas que gestionan información sensible (freelancers, contadores, abogados) y quieren configurar reglas de cuarentena más estrictas.
3. **Administrador del sistema (interno del equipo):** monitorea el funcionamiento del motor de clasificación y revisa métricas de falsos positivos/negativos.

**Sistemas externos con los que interactúa:**
- **Gmail API / OAuth 2.0** — para leer y mover correos.
- **Servicios de reputación de dominios / URLs** (ej. Google Safe Browsing, VirusTotal) — para enriquecer el análisis de enlaces.
- **Motor / modelo de IA** (propio o vía API de un LLM) — para el análisis semántico del contenido.
- **Base de datos** — para historial de análisis y configuración del usuario.

**Diagrama de contexto:**
 
```mermaid
graph TD
    U1[Usuario final] -->|configura y revisa alertas| APP[MailShield AI]
    U2[Usuario avanzado] -->|ajusta reglas de cuarentena| APP
    APP -->|lee/mueve correos vía OAuth| GMAIL[Gmail API]
    APP -->|consulta reputación de dominios/URLs| SAFE[Google Safe Browsing / VirusTotal]
    APP -->|analiza contenido del correo| IA[Motor de clasificación IA]
    APP -->|guarda historial y configuración| DB[(Base de datos)]
    ADMIN[Administrador del sistema] -->|monitorea métricas| APP
```
 
### 1.4 Descripción del proceso de interacción
 
**Flujo — Usuario final:**
 
```mermaid
flowchart TD
    A[Usuario conecta su cuenta de Gmail] --> B[Sistema solicita permisos OAuth]
    B --> C[Sistema sincroniza correos entrantes]
    C --> D[Motor de IA analiza remitente, dominio, enlaces, adjuntos y contenido]
    D --> E{Nivel de riesgo}
    E -->|Seguro| F[Correo permanece en bandeja de entrada]
    E -->|Sospechoso| G[Se notifica al usuario con explicación del riesgo]
    E -->|Malicioso| H[Correo se mueve a cuarentena / se bloquea]
    G --> I[Usuario decide: marcar como seguro / eliminar]
    H --> J[Usuario revisa cuarentena y decide acción]
```
 
**Flujo — Administrador:** inicia sesión en el panel interno → consulta métricas de clasificación (falsos positivos/negativos, volumen procesado) → ajusta umbrales del modelo si es necesario.
 
### 1.5 Glosario de términos
 
| Término | Definición |
|---|---|
| Phishing | Técnica de ingeniería social que busca engañar al usuario para que revele información sensible o ejecute una acción dañina. |
| Suplantación de identidad (spoofing) | Falsificación del remitente o dominio de un correo para hacerlo parecer legítimo. |
| Cuarentena | Espacio aislado donde se retienen correos considerados de alto riesgo antes de que el usuario los abra. |
| Falso positivo | Correo legítimo clasificado incorrectamente como malicioso. |
| Falso negativo | Correo malicioso clasificado incorrectamente como seguro. |
| SPF / DKIM / DMARC | Protocolos de autenticación de correo que verifican que el remitente esté autorizado a enviar en nombre de un dominio. |
| OAuth 2.0 | Protocolo de autorización usado para que la app acceda a la cuenta de Gmail sin manejar la contraseña del usuario. |
| Nivel de riesgo (risk score) | Valor calculado por el modelo de IA que resume la probabilidad de que un correo sea malicioso. |
 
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