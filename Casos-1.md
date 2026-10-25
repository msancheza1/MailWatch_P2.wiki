# MailWatch P2

## Informe de ejecución y análisis de casos de prueba

**Documento de apoyo para presentación en video**  
**Fecha de ejecución:** 22 de octubre de 2026  
**Repositorio:** [msancheza1/MailWatch_P2](https://github.com/msancheza1/MailWatch_P2)

## 1. Resumen ejecutivo

Se ejecutaron **68 casos automatizados**: **61 aprobados y 7 fallidos**, para una aprobación de **89,7 %**. Las suites de integración de registro y retroalimentación pasaron completamente. También pasaron los builds de backend y frontend y el lint del backend.

Se encontraron seis fallos en pruebas unitarias porque los módulos de prueba no proporcionan dependencias de NestJS; una prueba e2e espera una respuesta que no coincide con la respuesta actual de la ruta raíz; y el lint del frontend reporta un problema de React Hooks. La validación visual del inicio de sesión quedó bloqueada porque PostgreSQL rechazó las credenciales configuradas.

| Indicador | Resultado |
|---|---:|
| Casos automatizados | 68 |
| Aprobados / fallidos | 61 / 7 |
| Porcentaje aprobado | 89,7 % |
| Suites automatizadas completas | 2 de 4 |
| Build backend / frontend | Aprobado / aprobado |
| Lint backend / frontend | Aprobado / fallido |

El porcentaje considera solo los casos automatizados; build, lint y exploración visual se informan por separado.

## 2. Alcance y método

- **Backend:** pruebas unitarias y e2e con Vitest; pruebas de integración de registro y retroalimentación con Node Test.
- **Persistencia de integración:** las suites US-08 y US-13 usan PGlite como base de datos aislada.
- **Frontend:** build, lint y exploración visual del inicio de sesión y registro en el navegador.

### Comandos ejecutados

```text
Backend:
npm run test -- --reporter=verbose
npm run test:e2e -- --reporter=verbose
npm run test:registration
npm run test:feedback
npm run build
npm run lint

Frontend:
npm run build
npm run lint
```

## 3. Resultados por suite

| Suite | Resultado | Análisis |
|---|---:|---|
| Backend unitario (Vitest) | 38 aprobados / 6 fallidos (44) | Pasaron casos de configuración, análisis, alertas y cuarentena. Seis pruebas de construcción de módulos no resuelven dependencias de NestJS. |
| Backend e2e (Vitest) | 0 aprobados / 1 fallido | `GET /` devolvió 401; la prueba esperaba 200 y el texto “Hello World!”. |
| Integración de registro US-13 | 13 aprobados / 0 fallidos | Se probaron registro, hash de contraseña, login/logout, duplicados, normalización, datos inválidos, límites de contraseña, sesiones y errores de persistencia. |
| Integración de retroalimentación US-08 | 10 aprobados / 0 fallidos | Se probaron falsos positivos/negativos, confirmaciones, reintentos, autenticación, entradas inválidas y errores de almacenamiento. |

## 4. Análisis de los casos fallidos

### Seis pruebas unitarias

| Prueba | Hallazgo |
|---|---|
| `AppController` — `root / should return "Hello World!"` | El módulo de prueba no proporciona `DatabaseService`, dependencia del controlador. Además, la expectativa conserva el texto del scaffold inicial, mientras que la implementación consulta la base de datos. |
| `AnalysisController` — `should be defined` | El módulo de prueba no proporciona `AnalysisService`. |
| `DashboardController` — `should be defined` | El guard de administración no puede resolver `DatabaseService` en el módulo de prueba. |
| `DashboardService` — `should be defined` | El módulo de prueba no proporciona `DatabaseService`. |
| `EmailController` — `should be defined` | El módulo de prueba no proporciona `EmailService`. |
| `EmailService` — `should be defined` | El módulo de prueba no proporciona `DatabaseService`. |

Estos fallos señalan carencias en la configuración de los módulos de prueba. Por sí solos no demuestran que los servicios de producción sean defectuosos.

### Prueba e2e

En `backend/test/app.e2e-spec.ts:22`, el caso exige HTTP 200 y “Hello World!”, pero recibió **HTTP 401 Unauthorized**. La expectativa parece conservar el comportamiento inicial del scaffold y no coincide con el comportamiento actual de la ruta raíz.

Antes de modificar la ruta o el test, debe definirse el contrato esperado de `GET /`: público o protegido. La prueba debe representar ese contrato, no cambiarse únicamente para obtener un resultado verde.

## 5. Build, lint y pruebas visuales

| Verificación | Resultado | Detalle |
|---|---|---|
| Backend — `npm run build` | **Aprobado** | NestJS compiló sin errores. |
| Backend — `npm run lint` | **Aprobado** | Oxlint terminó con código de salida 0. |
| Frontend — `npm run build` | **Aprobado** | TypeScript y Vite generaron el bundle de producción. |
| Frontend — `npm run lint` | **Fallido** | `frontend/src/pages/Dashboard.tsx:68`, regla `react-hooks/set-state-in-effect`: el efecto invoca `refreshStats()`, que produce actualizaciones de estado. |
| Validación visual de contraseñas distintas | **Aprobado** | El formulario mostró “Las contraseñas no coinciden” antes de enviar una solicitud. |
| Inicio de sesión visual | **Bloqueado por entorno** | PostgreSQL rechazó la contraseña del usuario `mailwatch` (código `28P01`); el backend respondió 500 y la interfaz presentó un error de conexión. |
| Dashboard y análisis end-to-end | **No completado** | No se continuó sin una conexión válida a la base de datos y una sesión funcional. |

La prueba visual de login **no** verifica el rechazo de una contraseña incorrecta del usuario final: la petición no pudo completar su acceso a PostgreSQL.

### Bloqueo de PostgreSQL

El frontend estaba disponible en `http://localhost:5173` y el backend en `http://localhost:3000`. La configuración Docker Compose del proyecto publica PostgreSQL en el puerto **5433**, pero Docker Desktop no estaba disponible. Otro PostgreSQL escuchaba en el puerto **5432** y rechazó la contraseña configurada para `mailwatch`. Por ello, el inicio de sesión y el recorrido completo de la aplicación no pudieron validarse contra la base real del proyecto.

Las suites US-08 y US-13 sí pasaron con PGlite aislado; son evidencia de las rutas y lógica de integración bajo esa base de prueba, pero no sustituyen la verificación con PostgreSQL del proyecto.

## 6. Evidencia visual

Las capturas documentan estados observados en el navegador. Las pruebas automatizadas de backend no producen una imagen de interfaz por cada caso.

### Evidencia 1 — Pantalla de inicio de sesión

<img width="2160" height="1500" alt="01-login" src="https://github.com/user-attachments/assets/1e49bb02-1507-46d6-8e28-9f729165091f" />

<img width="689" height="490" alt="01-login" src="https://github.com/user-attachments/assets/77aeebc1-12b0-4106-959e-d4baa8d1e622" />


### Evidencia 2 — Formulario de registro

<img width="1823" height="1106" alt="02-register" src="https://github.com/user-attachments/assets/a3a99849-5c01-4d4b-b324-7b82f320befb" />


### Evidencia 3 — Validación de contraseñas distintas

<img width="1823" height="1202" alt="03-register-password-mismatch" src="https://github.com/user-attachments/assets/8f0e18c1-a06e-4a62-9f2f-0cc645ab486a" />


### Evidencia 4 — Error de conexión a la base de datos

<img width="1823" height="1040" alt="04-login-database-error" src="https://github.com/user-attachments/assets/d2155365-9ec8-4737-9fb9-9e19d3b76192" />


## 7. Acciones recomendadas

1. **Bloqueante — base de datos:** iniciar PostgreSQL del proyecto en el puerto 5433 y verificar las credenciales y variables de entorno del backend. Repetir registro/login y abrir el dashboard sin errores 500.
2. **Alta — pruebas unitarias:** proporcionar mocks para los providers requeridos por los módulos de prueba.
3. **Alta — contrato e2e:** definir si `GET /` debe ser pública o protegida y ajustar el test según ese contrato.
4. **Media — lint frontend:** corregir el hallazgo de React Hooks en `Dashboard.tsx` sin desactivar la regla.
5. **Cierre — revalidación:** volver a ejecutar las suites y capturar registro exitoso, login y navegación al dashboard con la base correcta.



