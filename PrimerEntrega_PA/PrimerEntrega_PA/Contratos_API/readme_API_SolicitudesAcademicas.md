# API de Gestión de Solicitudes Académicas — Guía de Integración

Breve guía práctica para equipos cliente que integrarán con la API de gestión del ciclo de vida de solicitudes académicas.

**Versión:** 1.0.0

---

## 1 — Resumen

Esta API expone endpoints REST para registrar, clasificar, asignar, procesar y auditar solicitudes académicas. Está pensada para clientes que necesitan un control estricto de estados, manejo de concurrencia por versión, y una integración desacoplada con servicios de asistencia (p.ej. clasificación por IA).

### Capacidades clave
- Crear y listar solicitudes con filtros y paginación.
- Ejecutar acciones transaccionales sobre una solicitud (clasificar, asignar, resolver, etc.).
- Consultar historial de eventos y auditoría.
- Solicitar sugerencias de clasificación a un servicio de asistencia.

---

## 2 — URLs base

La API está expuesta bajo un prefijo de versión; en el contrato actual el servidor base es relativo:

- Base: `/api/v1`

En despliegues reales se espera un host completo (p. ej. `https://api.universidad.edu/api/v1`).

---

## 3 — Autenticación

Todos los endpoints requieren autorización vía token Bearer:

Authorization: Bearer <JWT>

Respuestas típicas:
- `401 Unauthorized` → token inválido o expirado.
- `403 Forbidden` → rol o permisos insuficientes.

---

## 4 — Control de concurrencia

Se utiliza *optimistic locking*: las operaciones de escritura que modifican una solicitud deben incluir el campo `version`. Si la versión en servidor difiere, la API responde con `409 Conflict` y un código de error indicativo (p. ej. `OPTIMISTIC_LOCK`).

Recomendación del cliente:
1. Leer recurso.
2. Aplicar cambios localmente sobre la versión leída.
3. Reintentar la operación si recibe `409` (obtener versión actualizada antes de reintentar).

---

## 5 — Flujo de estados (resumen)

Estados definidos en el contrato:

- `CREADA`
- `EVALUADA`
- `EN_PROCESO`
- `RESUELTA`
- `CERRADA`
- `RECHAZADA`
- `CANCELADA`
- `ESCALADA`

Algunos estados son finales/inmutables (`CERRADA`, `RECHAZADA`, `CANCELADA`). Validar estado antes de ejecutar transiciones.

---

## 6 — Endpoints principales

- `GET /solicitudes` — Listar solicitudes con filtros y paginación.
- `POST /solicitudes` — Crear nueva solicitud.
- `GET /solicitudes/{id}` — Obtener detalle de una solicitud.
- `PATCH /solicitudes/{id}` — Editar solicitud (contrato permite sólo en estado `CREADA`).
- `POST /solicitudes/{id}/acciones` — Ejecutar una acción (payload describe la acción y `version`).
- `GET /solicitudes/{id}/eventos` — Obtener historial de eventos.
- `GET /usuarios` — Listado de usuarios.
- `POST /asistencias/clasificacion` — Solicitar sugerencia de clasificación por IA.

Parámetros de `GET /solicitudes` (filtros comunes): `estado`, `prioridad`, `tipo`, `responsable`, `fechaInicio`, `fechaFin`, `pagina`, `tamanio`.

---

## 7 — Contratos (resumen de modelos)

Solicitud (campos relevantes):

- `id`: integer
- `titulo`: string
- `descripcion`: string
- `estado`: enum (ver estados)
- `prioridad`: enum (BAJA, MEDIA, ALTA, CRITICA)
- `tipoId`: integer
- `solicitanteId`: integer
- `responsableId`: integer
- `fechaCreacion`, `fechaActualizacion`: date-time

Crear solicitud (`CrearSolicitudRequest`): requiere `titulo`, `descripcion`, `tipoId`, `solicitanteId`.

Acciones (`AccionSolicitudRequest`): requiere `accion` (enum `TipoAccion`), `version` y un objeto `datos` para parámetros dependientes de la acción.

Asistencia de clasificación (`AsistenciaClasificacionRequest`): requiere `descripcion`; respuesta contiene `tipoSugerido`, `prioridadSugerida`, `confianza` y `explicacion`.

---

## 8 — Enums importantes

Prioridad: `BAJA`, `MEDIA`, `ALTA`, `CRITICA`.

Tipo de acción (`TipoAccion`): `CLASIFICAR`, `ASIGNAR`, `INICIAR_PROCESO`, `RESOLVER`, `CERRAR`, `RECHAZAR`, `CANCELAR`, `REABRIR`, `ESCALAR`.

---

## 9 — Paginación y respuesta de listados

`GET /solicitudes` devuelve un objeto con `data` (array de `Solicitud`) y `meta` con `totalRegistros`, `paginaActual`, `totalPaginas`.

Parámetros `pagina` y `tamanio` controlan la paginación; usar límites razonables en el cliente (p. ej. `tamanio <= 100`).

---

## 10 — Manejo de errores (estándar sugerido)

Formato recomendado de error:

```
{
	"timestamp": "2024-01-01T12:00:00Z",
	"status": 400,
	"error": "Bad Request",
	"code": "VAL-001",
	"message": "Campo X inválido",
	"path": "/solicitudes",
	"details": []
}
```

Códigos específicos a manejar en cliente: `OPTIMISTIC_LOCK` (409), `TRANSICION_INVALIDA`, `SOLICITUD_INMUTABLE`, `RECURSO_NO_ENCONTRADO` (404).

---

## 11 — Validaciones (resumen)

- `CrearSolicitudRequest`:
	- `titulo`: no vacío
	- `descripcion`: mínimo recomendado 30 caracteres
	- `solicitanteId`: formato numérico
- Campos de acciones: `version` obligatorio en escrituras.

---

## 12 — Ejemplos rápidos

Crear solicitud (request):

```
POST /api/v1/solicitudes
{
	"titulo": "Cambio de asignatura",
	"descripcion": "Solicito cambio de asignatura por conflicto de horario...",
	"tipoId": 2,
	"solicitanteId": 1000234567
}
```

Respuesta (201):

```
{
	"id": 4821,
	"estado": "CREADA",
	"version": 1
}
```

Ejecutar acción de clasificación:

```
POST /api/v1/solicitudes/{id}/acciones
{
	"accion": "CLASIFICAR",
	"version": 1,
	"datos": { "tipoSolicitudId": 2, "nivelPrioridad": "ALTA" }
}
```

---

## 13 — Recomendaciones de integración

- Implementar reintentos exponenciales para errores transitorios (`5xx`, timeouts).
- Manejar `401` con refresh token automático (si aplica).
- Centralizar manejo de errores y códigos de negocio (`OPTIMISTIC_LOCK`, `TRANSICION_INVALIDA`).
- Respetar `version` en todas las escrituras; evitar sobrescribir sin validar.
- Aplicar timeouts HTTP en cliente y límites de paginación para evitar paginaciones muy pesadas.
- Preferir polling/colas para integraciones con servicios IA que devuelven procesamiento asíncrono (202 → en proceso).

---

## 14 — Buenas prácticas para cliente

- Validar el estado del recurso antes de intentar transiciones.
- Mostrar mensajes amigables al usuario según `code` de error.
- Registrar eventos importantes para auditoría local (crear, asignar, cerrar).

---

## Contacto

Equipo de Desarrollo — soporte@universidad.edu

---

Archivo generado a partir del contrato OpenAPI `SolicitudesAcademicas_OpenApi.yaml`.

