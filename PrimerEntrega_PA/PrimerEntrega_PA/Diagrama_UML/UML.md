# Sistema de Gestión de Solicitudes Académicas

## 1. Descripción general

El sistema administra el ciclo de vida de solicitudes realizadas por miembros de la comunidad académica.

El modelo de dominio se apoya en principios de:

- **Domain‑Driven Design (DDD)**
- Arquitectura en capas
- Control de concurrencia optimista
- Agregado con consistencia transaccional
- Máquina de estados explícita
- Separación modular del dominio

La entidad central es **Solicitud**, definida como *Aggregate Root*; su responsabilidad es mantener la integridad interna del agregado y aplicar las reglas de negocio.

## 2. Modelo de dominio

El dominio se divide en tres módulos principales:

### 2.1 Identidad y acceso

Gestiona autenticación, autorización y control de usuarios.

**Entidades:**

- Usuario
- Rol
- NombreRol (Enum)

**Características:**

- Asociación uno a uno entre Usuario y Rol.
- Estado activo/inactivo.
- Autenticación mediante credenciales.
- Versionado optimista (`version`).
- Restricción de acceso basada en rol.

### 2.2 Catálogo

Define configuraciones dinámicas que afectan el comportamiento del sistema.

**Entidades:**

- TipoSolicitud
- ReglaPrioridad
- NivelPrioridad (Enum)

**Responsabilidades:**

- Establecer tiempos máximos de atención.
- Evaluar reglas dinámicas para calcular prioridad.
- Permitir múltiples reglas simultáneas y versionadas.

Las reglas de prioridad retornan un `NivelPrioridad` según condiciones evaluadas sobre una `Solicitud`.

### 2.3 Solicitudes (Aggregate Root)

La entidad `Solicitud` es el núcleo funcional del sistema. Se encarga de:

- Registrar nuevas solicitudes.
- Clasificar por tipo.
- Gestionar prioridad.
- Asignar responsables.
- Controlar transiciones de estado.
- Registrar historial.
- Integrar sugerencias de IA.
- Aplicar reglas de cierre, cancelación y rechazo.

**Entidades internas del agregado:**

- Asignacion
- HistorialSolicitud
- SugerenciaIA

Estas sub‑entidades sólo existen dentro del agregado `Solicitud` y no pueden persistir de forma independiente.

## 3. Máquina de estados

`Solicitud` implementa una máquina de estados explícita con los siguientes estados:

- REGISTRADA
- CLASIFICADA
- EN_ATENCION
- ATENDIDA
- CERRADA
- RECHAZADA
- CANCELADA
- VENCIDA
- IMPUGNADA

**Reglas generales:**

- Sólo puede cerrarse desde `ATENDIDA`.
- `CERRADA`, `RECHAZADA` y `CANCELADA` son estados finales.
- Si se excede el tiempo máximo definido por el `TipoSolicitud`, la solicitud transita a `VENCIDA`.
- Cada reapertura incrementa un contador interno con un tope de negocio.
- El agregado bloquea cualquier transición inválida.

## 4. Relaciones del modelo

| Relación                          | Tipo                  | Descripción                                      |
|-----------------------------------|-----------------------|--------------------------------------------------|
| Solicitud – Usuario (solicitante) | Muchos a uno          | Solicitante obligatorio                          |
| Solicitud – TipoSolicitud         | Muchos a uno          | Clasificación obligatoria                        |
| Solicitud – EstadoSolicitud       | Asociación obligatoria| Estado actual de la máquina                      |
| Solicitud – NivelPrioridad        | Asociación obligatoria| Nivel de urgencia                                |
| Solicitud – CanalOrigen          | Asociación obligatoria| Medio de creación                                |
| Solicitud – MotivoRechazo        | Asociación opcional   | Sólo cuando estado = RECHAZADA                  |
| Solicitud – Asignacion           | Composición 1‑a‑muchos| Historial de responsables; sólo una activa      |
| Solicitud – HistorialSolicitud    | Composición 1‑a‑muchos| Mínimo uno; asegura trazabilidad                |
| Solicitud – SugerenciaIA         | Asociación 1‑a‑1 opc. | No modifica sin validación                      |
| Usuario – Rol                    | Asociación 1‑a‑1      | Determina permisos                              |

## 5. Reglas de negocio

- Toda solicitud debe tener solicitante válido y activo.
- Debe asociarse a un `TipoSolicitud` existente.
- Debe registrar al menos un evento en el historial.
- Sólo usuarios activos pueden ser responsables o ejecutar acciones.
- Responsables deben tener rol `COORDINADOR` o `ADMINISTRATIVO`.
- Sólo una asignación activa por solicitud.
- Reaperturas incrementan `contadorReaperturas`.
- Sugerencias de IA deben tener confianza entre `0.0` y `1.0` y requieren validación humana.

## 6. Concurrencia y consistencia

El sistema aplica control de concurrencia optimista a través del atributo `version` en las entidades:

- Usuario
- TipoSolicitud
- ReglaPrioridad
- Solicitud

Este enfoque evita pérdida de actualizaciones en situaciones concurrentes.

El uso de `Solicitud` como Aggregate Root asegura que todas las modificaciones dentro del agregado se realicen en una única transacción, preservando la consistencia.

## 7. Validaciones del dominio

- Email único y con formato válido.
- Usuario debe estar activo para operar.
- Tiempo máximo de atención definido por tipo.
- Confianza de IA dentro del rango permitido.
- Enumeraciones actúan como restricciones fuertes del dominio.
- Transiciones inválidas de estados están prohibidas.

## 8. Estructura recomendada del proyecto

```
domain/
 ├── identidad/
 ├── catalogo/
 ├── solicitudes/
application/
infrastructure/
interfaces/
```
