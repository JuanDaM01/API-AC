# 📘 Sistema de Triage y Gestión de Solicitudes Académicas
## Modelo Formal de Estados

### 📌 1. Descripción general

Este documento formaliza el **modelo de estados** para el recurso principal _Solicitud_.

Incluye:

- Estados de negocio obligatorios
- Estados técnicos transitorios
- Manejo explícito de errores
- Integración opcional con IA
- Control de consistencia transaccional
- Estados finales inmutables

El diseño persigue:

- 🔒 **Consistencia transaccional**
- 🔁 **Manejo explícito de fallos**
- 🧩 **Separación entre lógica de negocio e infraestructura**
- 📊 **Trazabilidad total** del ciclo de vida
- 🤖 **Independencia de servicios de IA**

---

### 🧱 2. Ciclo de vida oficial (RF‑04)

Toda solicitud nace en el estado inicial:

```
REGISTRADA
```

y termina en uno de estos estados terminales (inmutables):

- ✅ `CERRADA`
- ❌ `RECHAZADA`
- 🚫 `CANCELADA`

Los estados finales no admiten modificaciones posteriores.

---

### 📂 3. Inventario de estados

#### 🟢 Estados de negocio

**REGISTRADA**

- Solicitud creada con datos básicos.
- Aún no ha sido clasificada.
- Acciones permitidas:
  - Clasificar manualmente
  - Solicitar sugerencia de IA
  - Cancelar
  - Rechazar por invalidez

**CLASIFICADA**

- Tipo y prioridad definidos, justificación guardada.
- Lista para ser asignada.
- Acciones permitidas:
  - Asignar responsable
  - Cancelar

**EN_ATENCION**

- Responsable asignado; solicitud activa.
- Núcleo operacional del flujo.
- Acciones permitidas:
  - Marcar como atendida
  - Escalar
  - Cancelar

**ATENDIDA**

- Resolución registrada por el responsable.
- Pendiente de cierre formal.
- Acciones permitidas:
  - Cerrar
  - Reabrir a `EN_ATENCION`

**ESCALADA**

- Intervención por un rol superior.
- Revisión prioritaria.
- Acciones permitidas:
  - Reasignar a `EN_ATENCION`
  - Permanecer en revisión

#### 🟡 Estados técnicos transitorios

**SUGIRIENDO_IA**

- Se consulta el servicio de IA para sugerencia.
- Subestados posibles:
  - `esperando_respuesta`
  - `procesando_sugerencia`
- Salidas:
  - `CLASIFICADA`
  - `ERROR_IA`
- Si ocurre un error (fallo de red, timeout, servicio caído), el flujo vuelve a permitir la acción manual sin bloquear el sistema.

**ASIGNANDO**

- Operación técnica de asignación de responsable.
- Subestados:
  - `validando_responsable`
  - `persistiendo_asignacion`
- Salidas:
  - `EN_ATENCION`
  - `ERROR_ASIGNACION`
- Ante error transaccional, rol inactivo o violación de integridad:
  - Se hace rollback y se regresa a `CLASIFICADA`.

**CERRANDO**

- Proceso técnico para el cierre formal.
- Subestados:
  - `validando_observacion`
  - `persistiendo_cierre`
  - `registrando_historial`
- Salidas:
  - `CERRADA`
  - `ERROR_CIERRE`
- Si falla en persistencia o transacción: rollback automático y retorno a `ATENDIDA`.

#### 🔴 Estados terminales

**CERRADA**

- Flujo completado con éxito.
- Historial íntegro.
- No permite cambios.

**RECHAZADA**

- Solicitud inválida o fuera de alcance.
- Estado permanente e inmutable.

**CANCELADA**

- Retirada por el solicitante.
- Flujo interrumpido voluntariamente.

---

### 🔄 4. Matriz de transiciones

| Origen         | Acción                       | Destino          |
|----------------|------------------------------|------------------|
| [*]            | `registrarSolicitud()`       | REGISTRADA       |
| REGISTRADA     | `solicitarSugerenciaIA()`    | SUGIRIENDO_IA    |
| SUGIRIENDO_IA  | `sugerenciaConfirmada()`     | CLASIFICADA      |
| SUGIRIENDO_IA  | `errorServicio()`            | ERROR_IA         |
| ERROR_IA       | `continuarManual()`          | REGISTRADA       |
| REGISTRADA     | `clasificarManual()`         | CLASIFICADA      |
| REGISTRADA     | `rechazarPorInvalidez()`     | RECHAZADA        |
| REGISTRADA     | `cancelarSolicitud()`        | CANCELADA        |
| CLASIFICADA    | `asignarResponsable()`       | ASIGNANDO        |
| ASIGNANDO      | `asignacionExitosa()`        | EN_ATENCION      |
| ASIGNANDO      | `falloTransaccion()`         | ERROR_ASIGNACION |
| ERROR_ASIGNACION | `rollback()`               | CLASIFICADA      |
| CLASIFICADA    | `cancelarSolicitud()`        | CANCELADA        |
| EN_ATENCION    | `registrarResolucion()`      | ATENDIDA         |
| EN_ATENCION    | `escalarSolicitud()`         | ESCALADA         |
| EN_ATENCION    | `cancelarSolicitud()`        | CANCELADA        |
| ESCALADA       | `reasignar()`                | EN_ATENCION      |
| ATENDIDA       | `cerrarSolicitud()`          | CERRANDO         |
| CERRANDO       | `cierreExitoso()`            | CERRADA          |
| CERRANDO       | `falloTransaccion()`         | ERROR_CIERRE     |
| ERROR_CIERRE   | `rollback()`                 | ATENDIDA         |
| ATENDIDA       | `reabrirAtencion()`          | EN_ATENCION      |

---

### 🔐 5. Precondiciones y postcondiciones

- **registrarSolicitud()**
  - *Pre*: usuario autenticado, datos mínimos completos
  - *Post*: recurso persistido, historial iniciado, estado=REGISTRADA

- **clasificarManual()**
  - *Pre*: estado REGISTRADA, tipo y prioridad válidos, justificación
  - *Post*: prioridad persistida, estado=CLASIFICADA

- **asignacionExitosa()**
  - *Pre*: responsable activo, transacción válida
  - *Post*: responsable registrado, estado=EN_ATENCION

- **registrarResolucion()**
  - *Pre*: estado EN_ATENCION, observación obligatoria
  - *Post*: fecha de resolución guardada, estado=ATENDIDA

- **cierreExitoso()**
  - *Pre*: estado ATENDIDA, observación de cierre, transacción completada
  - *Post*: historial registrado, estado=CERRADA, inmutabilidad activada

---

### 🎯 6. Camino feliz

Flujo sin incidencias técnicas ni operativas:

```
REGISTRADA → CLASIFICADA → ASIGNANDO → EN_ATENCION → ATENDIDA → CERRANDO → CERRADA
```

Características: sin errores IA, sin cancelaciones ni escalas. Resultado final: `CERRADA`.

---

### ⚠️ 7. Flujos alternos

- **Riesgos técnicos**: `ERROR_IA`, `ERROR_ASIGNACION`, `ERROR_CIERRE`
- **Riesgos operativos**: escalado, reapertura desde `ATENDIDA`
- **Finalización anticipada**: `CANCELADA`, `RECHAZADA`

---

### 🔒 8. Garantías del modelo

- Validación estricta de transiciones
- Rollback ante fallos técnicos
- Estados finales inmutables
- Independencia de servicios de IA
- Auditoría obligatoria
- Separación negocio/infraestructura
- Prevención de corrupción de estado

---

### 🏁 9. Conclusión

El modelo de estados de la **Solicitud**:

- Cumple RF‑01 a RF‑13
- Asegura coherencia del ciclo de vida
- Maneja errores técnicos de forma explícita
- Mantiene trazabilidad total
- Funciona con o sin IA
- Es formal, consistente y controlado

Apto para una implementación basada en el patrón _State_ (por ejemplo, en Spring Boot).