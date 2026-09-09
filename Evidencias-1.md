# Evidencias Sprint 1
 
Durante el Sprint 1 se realizó la distribución de responsabilidades entre los integrantes del equipo para desarrollar las funcionalidades del MVP de MailWatch.
 
Las evidencias del trabajo se gestionaron mediante GitHub, utilizando:
 
- Issues para la definición y seguimiento de historias de usuario.
- GitHub Projects para la organización del backlog.
- Ramas y Pull Requests para la integración del código.
- Commits para mantener la trazabilidad de los cambios realizados.
---
 
# Distribución de responsabilidades
 
## Hellen Yanes (@hyanesd)
 
Responsabilidades:
 
- Apoyo en la documentación del proyecto.
- Participación en la definición y organización de requerimientos.
- Apoyo en la construcción de la Wiki del Sprint.
- Participación en la revisión de historias de usuario y criterios de aceptación.
Evidencias:
 
- Participación como colaboradora del repositorio.
- Aportes relacionados con documentación y organización del proyecto.
---
 
## José Miguel sanchez (@josemisanfer)
 
Responsabilidades:
 
- Desarrollo y apoyo en funcionalidades del backend.
- Participación en la implementación de historias de usuario del Sprint.
- Apoyo en integración y validación de funcionalidades.
Evidencias:
 
- Participación como colaborador del repositorio.
- Desarrollo asociado a las funcionalidades asignadas durante el Sprint.
---
 
## Juan Esteban Martínez (@JuanMartinez1906)
 
Responsabilidades:
 
- Desarrollo de funcionalidades asignadas del sistema.
- Apoyo en la implementación técnica del producto.
- Participación en pruebas e integración del código.
Evidencias:
 
- Participación como colaborador del repositorio.
- Cambios gestionados mediante ramas y commits.
---
 
## Samuel Moncada (@Mejia1406)
 
Responsabilidades:
 
- Implementación del backend principal de MailWatch.
- Desarrollo del módulo de análisis de correos.
- Creación de reglas para identificación de indicadores sospechosos.
- Construcción del dataset inicial de correos.
- Desarrollo del dashboard del sistema.
- Configuración e integración de módulos backend.
Evidencias:
 
- Commits asociados al desarrollo del backend, análisis y dashboard.
- Integración de funcionalidades mediante Pull Requests.
---
 
## Juan José Osorio Arango (@Osor10)
 
Responsabilidades:
 
- Apoyo en desarrollo de funcionalidades del proyecto.
- Participación en pruebas y validación del sistema.
- Apoyo en documentación y seguimiento del Sprint.
Evidencias:
 
- Participación como colaborador del repositorio.
- Trabajo gestionado mediante GitHub.
---
 
## Mariana Sánchez (@msancheza1)
 
Responsabilidades:
 
- Implementación de la US-03 — Clasificación del correo.
- Desarrollo del clasificador de riesgo.
- Implementación de categorías:
  - Safe.
  - Suspicious.
  - Malicious.
- Creación del servicio de clasificación.
- Creación del endpoint de clasificación.
- Desarrollo de pruebas para validar los diferentes escenarios.
- Integración de la funcionalidad con el backend.
Evidencias:
 
- Rama:
```text
feature/us-03-classification
```
 
- Pull Request relacionado con la implementación de US-03.
- Pruebas realizadas:
```text
Score 90 → Malicious
Score 50 → Suspicious
Score 10 → Safe
```
 
---
 
# Evidencia de integración del Sprint
 
El desarrollo del Sprint 1 fue integrado mediante GitHub utilizando el flujo:
 
```text
Historia de usuario
      ↓
Desarrollo en rama
      ↓
Commit
      ↓
Pull Request
      ↓
Integración a main
```
 
Esto permitió mantener la trazabilidad entre las funcionalidades planteadas en el backlog y las implementaciones realizadas.
 
---
 
# Resumen de participación
 
| Integrante | Aporte principal |
|---|---|
| Hellen Yanes | Documentación y organización del proyecto |
| José Miguel Sanchez| Desarrollo e integración de funcionalidades |
| Juan Esteban Martínez | Desarrollo y apoyo técnico |
| Samuel Moncada | Backend, análisis de correos y dashboard |
| Juan José Osorio | Desarrollo, pruebas y documentación |
| Mariana Sánchez | US-03 clasificación del correo y pruebas |
 