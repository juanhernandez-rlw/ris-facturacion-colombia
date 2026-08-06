---
tipo: analisis
area: arquitectura
tema: facturacion
estado: propuesta
fuentes: ["[[Estrategia de validación y prevención de errores del RIPS]]", "[[Inventario de cruces (RVC-RVG) — cobertura del validador]]", "[[Ciclo de vida de la FEV — estados y operaciones asíncronas]]"]
relacionado: ["[[Notas crédito y débito (NC · ND) — flujo, campos y reglas]]", "[[Requisitos funcionales — glosas y devoluciones (RF-GL)]]"]
etiquetas: [rips, muv, errores, ux, resolucion, diseño]
actualizado: 2026-07-30
---

# Errores del envío del RIPS — taxonomía y opciones de resolución (UX)

> [!abstract] Qué es
> Mapa de **todo lo que puede fallar al transmitir FEV+RIPS al MUV** (`LoginSISPRO → CargarFevRips → ConsultarCUV`) y, por cada familia de error, **qué opciones le damos al usuario para resolverlo**. Diseño, sin implementación. La premisa hereda de la [[Estrategia de validación y prevención de errores del RIPS|estrategia]]: la mejor "resolución" es la prevención — esto cubre lo que igual se escapa.

## 0 · Dónde ocurre el error

El envío tiene tres planos de falla, en orden:

1. **Transporte** — la llamada no llega o no vuelve (auth, red, servicio, interrupciones).
2. **Validación del MUV** — llega, y el MUV responde `estado=false` con `ResultadosValidacion.Observaciones` (códigos RVC/RVG; cada uno es *rechazo* o *notificación*).
3. **Coherencia con lo ya emitido** — el RIPS no cuadra con la **FEV timbrada** (inmutable: ya tiene CUFE) o con sistemas nacionales (BDUA/RETHUS/RUAF/MIPRES).

La distinción clave para la UX: **quién es el dueño del dato malo** (RIPS regenerable · FEV inmutable · maestro · fuente externa) determina **qué opción de solución se ofrece**.

---

## 1 · Taxonomía de errores × opciones de resolución

### T · Técnicos / transporte
| Error | Ejemplo | Opciones para el usuario |
|---|---|---|
| T1 Credenciales SISPRO inválidas/expiradas | `LoginSISPRO` falla | Aviso claro "credenciales del MUV vencidas" + acción **"Actualizar credenciales"** (pantalla de configuración, rol admin). NO reintentar en loop. |
| T2 MUV caído / timeout | sin respuesta | **Reintento con backoff y tope** (flujo 3.1) + **cola de envío diferido** ("se transmitirá cuando el servicio vuelva") + banner de estado del servicio. |
| T3 Interrupción a mitad (resultado desconocido) | corte tras `CargarFevRips` | **NUNCA reenviar a ciegas**: botón **"Consultar estado"** (`ConsultarCUV`) — regla de idempotencia del [[Ciclo de vida de la FEV — estados y operaciones asíncronas|ciclo]]. Si ya hay CUV → avanzar; si no → reintentar. |
| T4 Duplicado (la factura ya tiene CUV) | reenvío accidental | Detectarlo con `ConsultarCUV` previo y **convertir el error en éxito** ("ya estaba validada — CUV: …"). |

### E · Estructura (RVG01/04/05 — JSON, tipo, tamaño)
Nuestro RIPS es **generado, no tecleado** → estos errores son *bugs nuestros*, no del usuario.
**Opción única**: mensaje "error del sistema (reportado al equipo)" + telemetría/alerta interna + acción **"Regenerar RIPS desde la orden"** y reintento. **No** ofrecer edición manual del JSON jamás.

### C · Contenido — enums y formatos (RVC001-005, 015-031, 096-098; RVG06)
Ya prevenidos por poka-yoke (selects/pickers/maxLength). El residuo llega por datos históricos o migrados.
**Opción**: corrección dirigida — la observación se traduce a **campo de origen** y se abre la orden con **deep-link al campo marcado**, mostrando el valor rechazado y el catálogo para reelegir. (El mapa RVC→ubicación ya existe en el checklist del gate local — se reutiliza.)

### K · Catálogos (CUPS · CIE · CUM/IUM · DANE · REPS · MIPRES · UNIRS)
Código no vigente **a la fecha de atención** (CUPS derogado, CIE actualizado, CUM vencido, sede no habilitada en REPS).
| Caso | Opciones |
|---|---|
| Código derogado/reemplazado | Typeahead con **sugerencia del vigente** ("el CUPS X fue reemplazado por Y") cuando el catálogo trae vigencias; reelegir y regenerar. |
| Catálogo local desactualizado | Acción **"Actualizar catálogos"** (sync tablas vivas SISPRO — método ya probado) + **"Revalidar"** sin reenviar. |
| `codPrestador`/sede (REPS) | El dato vive en el **maestro** → deep-link al admin (sedes), corregir allá, regenerar. |

### R · Relación interna (doc↔edad, fechas, dx↔sexo/edad, recaudo, duplicados — RVC006-098 núcleo; RVG12/13)
La mayoría ya se corta **en captura** (Batches B1-B9 del [[Inventario de cruces (RVC-RVG) — cobertura del validador|inventario]]). Si el MUV rechaza algo que el gate local no vio = **gap del motor** → doble acción:
1. **Para el usuario**: igual que C — deep-link al campo con la regla explicada (ej. RVC007: "un CC no corresponde a 9 años — cambia el tipo de documento a TI"), con **sugerencia del valor coherente** cuando es derivable. Los datos del paciente se corrigen con el **modo "Editando paciente"** (ya existe) para que la corrección persista en el directorio y no reaparezca en la próxima factura.
2. **Para nosotros**: cada rechazo de esta familia alimenta un **backlog automático de gaps del motor** (la regla faltante se implementa y el error se vuelve imposible).

### X · Cruces con la FEV (RVG02/08/09/10/19 · RVC001/004/005/014/017/034-037/044/091 · CIN006)
El más delicado: la FEV **ya está timbrada** (CUFE, inmutable). Hay que diagnosticar **de qué lado está el error**:
| Diagnóstico | Opciones |
|---|---|
| El dato malo está en el **RIPS** (la factura está bien) | **Corregir RIPS + retransmitir** (mismo CUFE). Wizard con **comparador FEV↔RIPS lado a lado** (NIT, nº factura, periodo, valores, cobertura) marcando la discrepancia. |
| El dato malo está en la **FEV** | No se edita: **"Anular y refacturar"** → **NC total** (flujo NC/ND ya existente en la bandeja) → nueva FEV corregida → nuevo envío. El wizard debe decir el costo ("anula la factura y emite una nueva") antes de ejecutar. |
| RVC005/CIN006 (tipoUsuario↔cobertura↔recaudo) | **Ya prevenido en captura** por la matriz DT1 §1.8 (poka-yoke del contrato + gate del backend, 2026-07-30). Si llega aquí es dato histórico → misma rama "anular y refacturar". |

### N · Sistemas nacionales (BDUA · RETHUS · RUAF-ND · MIPRES)
"Verdades externas" que el RIPS no puede garantizar solo (familia D del inventario).
| Caso | Opciones |
|---|---|
| Error de **captura** local (nº de registro del profesional mal digitado, ID MIPRES con typo) | Corregir el dato local (directorio de profesionales / campo MIPRES) y retransmitir. |
| Profesional no inscrito en RETHUS (RVG11) | **Cambiar el profesional** de la orden (directorio) o gestionarlo fuera (inscripción) → estado **"en disputa/espera externa"** con recordatorio; no bloquear el resto de la bandeja. |
| Afiliación BDUA no coincide (régimen/EPS del paciente) | Verificación con el paciente/EPS; si el pagador real es otro → **anular y refacturar al pagador correcto** (rama X). **Prevención futura: consultar BDUA en la captura** de la orden (integración). |
| Fallecido RUAF (RVC098) | Revisión de fechas del servicio; si el servicio es legítimo (≤48h) corregir fechas; si no, es un caso administrativo → disputa. |

### W · Notificaciones del MUV (no bloquean)
El MUV puede validar (entrega **CUV**) con observaciones tipo *notificación*.
**Opciones**: no frenar el flujo (igual que el MUV); registrar las notificaciones **por factura** en una vista propia; señal de **reincidencia** ("esta notificación salió en las últimas N facturas → corrígelo en el maestro/plantilla para que deje de salir").

---

## 2 · Patrón transversal (el "cómo" genérico de la pantalla de rechazo)

1. **Traducir**: cada `Observación` RVC/RVG → mensaje humano + **campo(s) de origen** (reutilizar el mapa RVC→ubicación del checklist del gate).
2. **Triage automático**: clasificar cada observación en su familia (T/E/C/K/R/X/N) y **proponer LA acción correcta por ítem** — nunca un "Reintentar" genérico para todo.
3. **Pantalla "Rechazo del MUV"** (dentro del modal de factura): lista de observaciones con código · mensaje traducido · dato actual · dónde se corrige, y **CTA por tipo**:
   - *Corregir en la orden* (deep-link al campo) · *Corregir paciente* (modo edición) · *Corregir maestro* (admin: convenio/contrato/sede) · *Actualizar catálogos + revalidar* · *Anular y refacturar (NC total)* · *Consultar estado / Reintentar* (solo técnica) · *Verificación externa* (panel F).
4. **Cierre del ciclo**: al terminar las correcciones, una sola acción **"Regenerar RIPS y retransmitir"** — con **re-gate local previo** (el motor debe dar 0 rechazos antes de permitir el reenvío; garantiza no quemar reintentos).
5. **Disciplina técnica** (del ciclo de vida): `ConsultarCUV` **antes** de todo reenvío · tope de reintentos · **bitácora por intento** (actor, timestamp, observaciones, CUFE/CUV — §2.6 del modelo de persistencia).
6. **Prevención primero**: cada error que llegue del MUV y fuera prevenible localmente = gap → el inventario RVC/RVG es el backlog (quedan: RVC050/066 con campos nuevos, B10, catálogos CUM/REPS).

## 3 · Matriz resumen

| Familia | Dueño del dato | Dónde se corrige | Acción principal | Base ya existente en el sandbox |
|---|---|---|---|---|
| T técnica | — | — | Consultar estado / reintentar con tope / credenciales | Estados `Rechazada·MUV` + "Reintentar transmisión" (sin tope ni consulta previa) |
| E estructura | sistema | — | Telemetría + regenerar RIPS | — |
| C contenido | orden | formulario de orden | Deep-link al campo + reelegir del catálogo | Checklist del gate (sin deep-link por campo) |
| K catálogos | orden / maestro | orden · admin · sync | Sugerir vigente / actualizar catálogo / corregir sede | Typeaheads CUPS/CIE/IUM/DANE; sync SISPRO probado |
| R relación | orden / paciente | orden · edición de paciente | Deep-link + sugerencia + persistir en directorio | Motor B1-B9 en vivo · modo "Editando paciente" |
| X FEV | RIPS **o** FEV | orden · flujo NC | Comparador FEV↔RIPS → corregir+retransmitir **o** NC total+refacturar | Flujo NC/ND completo en la bandeja · matriz RVC005 en captura |
| N nacionales | externo / captura | directorio · disputa | Corregir captura / cambiar profesional / disputa con recordatorio | Directorio de médicos (backend) |
| W notificaciones | orden / maestro | siguiente factura | Registrar + señal de reincidencia | — |

## 4 · Qué faltaría construir (si se decide implementar)

1. **Mapeo RVC→campo compartido** front/backend (hoy solo vive en el checklist local).
2. **Pantalla de rechazo con triage** en el modal de factura (hoy: solo "Reintentar transmisión").
3. **Comparador FEV↔RIPS** para la familia X.
4. **Wizard "corregir y retransmitir" vs "anular y refacturar"** (reusa NC/ND).
5. `ConsultarCUV` previo + tope de reintentos + bitácora visible.
6. **Panel "verificación externa"** (familia N) con estados de disputa.
7. Vista de **notificaciones del MUV** con reincidencia.
8. Cola de **contingencia/envío diferido** (familia T).

## 5 · Estado del prototipo (2026-07-30): vías implementadas vs documentados sin vía

Prototipado en la bandeja del sandbox (PR #91): panel de triage + **banco de pruebas** (FERIS-000013..020, una factura por familia) + **editores de corrección por código** (`EDITOR_OBS`): opciones (elegir el valor correcto del catálogo/enum), texto (corregir el dato) o confirmar (operación del sistema). Al aplicar, la corrección queda visible en la observación y la retransmisión corre con re-gate + `ConsultarCUV` previo.

**Con vía de corrección en la app (implementada en el prototipo):**
`RVC020` vía de ingreso (opciones) · `RVC016`/`RVC063` CUPS/IUM vigente (opciones) · `RVC007` tipo de documento (opciones) · `RVC039` fechas invertidas (confirmar) · `RVG13` duplicado (confirmar) · `RVC004`/`RVC036` corrección del RIPS desde la FEV (confirmar; la vía alterna —NC total→refacturar— es el flujo real de notas) · `RVG11` cambiar profesional (opciones) · `RVC025` ID MIPRES (texto) · `RVC098` fecha del servicio (texto) · `MUV-TIMEOUT` ConsultarCUV (confirmar) · `RVG04` regenerar RIPS (confirmar) · `RVC018`/`RVC033` notificaciones (corrección para la próxima).

**SIN vía en la app aún — documentados para revisar en detalle:**

| Caso | Por qué no hay vía | Qué habría que construir / decidir |
|---|---|---|
| `MUV-AUTH` credenciales SISPRO vencidas | No existe pantalla de configuración de credenciales del MUV | Pantalla de configuración (rol admin) + almacenamiento seguro del token + prueba de conexión |
| `RVC002` sede no habilitada en REPS | El maestro de sedes (codPrestador/habilitación REPS) no existe como pantalla del admin | Maestro de sedes en el admin + sync/validación contra REPS (catálogo impracticable de embeber — decidir integración) |
| Disputas externas (RETHUS/RUAF/MIPRES con la fuente errada) | La corrección es un trámite FUERA de la app | Definir el estado "en disputa": SLA, recordatorios, evidencias adjuntas y qué pasa con la factura mientras tanto |
| Cola de contingencia (MUV caído) | El reintento existe; la cola diferida no | Cola de envío diferido + banner de estado del servicio + reanudación automática |

En el prototipo estos casos ofrecen **"Documentar para revisión"** (badge `Documentado — sin vía en la app`), que en producción debería alimentar un registro revisable (no solo un badge).

## Relacionado
- [[Errores del envío del RIPS — matriz de variantes de UI]] — inventario exhaustivo generado del código (17 códigos, dimensiones y estados del panel); espejo en Figma RIS-Colombia 660-32133.
[[Estrategia de validación y prevención de errores del RIPS]] · [[Inventario de cruces (RVC-RVG) — cobertura del validador]] · [[Ciclo de vida de la FEV — estados y operaciones asíncronas]] · [[Notas crédito y débito (NC · ND) — flujo, campos y reglas]] · [[_MOC Arquitectura]]
