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