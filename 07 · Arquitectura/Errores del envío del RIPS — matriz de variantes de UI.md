---
tipo: referencia
area: arquitectura
actualizado: 2026-08-03
---

# 🧩 Errores del envío del RIPS — matriz de variantes de UI

Inventario EXHAUSTIVO de las variantes que la UI de rechazo del MUV puede renderizar — para revisar copies y diseño con la garantía de que **si una variante no está aquí, no existe en el código**.

- **Fuente de la verdad**: `sandboxes/management/src/host/facturaModel.ts` (+ `FacturaModal.tsx`) — este documento se **genera extrayendo del código** (no se edita a mano; regenerar al crecer el catálogo).
- **Espejo en Figma**: [Design system Unified · nodo 483-118738](https://www.figma.com/design/irH1H6Nfp49TK1bHV2OtzD/Design-system-Unified?node-id=483-118738) — dentro de la Section 13 (482:118241). Generado el 2026-08-06 desde el mismo catálogo: 17 tarjetas de código + los bloques de estado de ocurrencia (5), editor inline (4), gate (4) y contexto de render (3).
  ⚠️ Queda una copia **OBSOLETA** en [RIS - Colombia · 660-32133](https://www.figma.com/design/bO2DjO1sAzqsQhF7WrdXga/RIS---Colombia?node-id=660-32133) (la primera versión, 2026-08-03): **no actualizar y no usar como referencia** — se conserva solo por historial. La única fuente viva es el nodo del Design System.
- **Diseño/decisiones detrás**: [[Errores del envío del RIPS — taxonomía y opciones de resolución (UX)]].

## A · Anatomía de la tarjeta — 8 dimensiones que generan variantes

**Nivel**
- rechazo — bloquea la retransmisión; cuenta en el gate
- notificación — chip “No bloquea”; CTA “Corregir para la próxima”; visible también en factura validada

**Familia (8, con tono de Tag)**
- T · Técnico — tono info
- E · Sistema (estructura) — tono neutral
- C · Contenido — tono warning
- K · Catálogo — tono warning
- R · Relación — tono warning
- X · Cruce con la FEV — tono error
- N · Verificación externa — tono info
- W · Notificación — tono neutral

**Chip de ámbito**
- “Toda la factura” (resalta: una decisión arregla todo el documento)
- “N ocurrencias · M usuarios”
- “N ocurrencias · M usuarios · K órdenes”

**Ocurrencias**
- 1 → CTAs a nivel tarjeta
- varias → fila por ocurrencia con “Corregir” individual + contador “x de y resueltas”
- todas con sugerencia → botón de vía masiva

**Estado de cada ocurrencia**
- pendiente (dato → sugerencia visibles)
- resuelta · badge “✓ Corregida” + línea “↳ detalle de la resolución”
- resuelta · badge “En disputa” + línea “↳ detalle de la resolución”
- resuelta · badge “Vía NC total” + línea “↳ detalle de la resolución”
- resuelta · badge “Documentado (revisión)” + línea “↳ detalle de la resolución”

**Editor inline (vía real)**
- opciones → select
- texto → TextInput
- confirmar → mensaje + botón Confirmar
- sin editor → CTA resuelve directo o documenta
- header “Corrigiendo: {ámbito}” · “Aplicando…” 700ms

**CTAs**
- propias del código (1–2 botones; vía documentada/disputa resuelven directo)
- por familia: R→Corregir paciente · C→Corregir en la orden · K→Usar código vigente · X→Corregir RIPS (la FEV está bien) + Anular y refacturar (NC total) · N→Corregir dato + Marcar en disputa · T→Consultar estado · E→Regenerar RIPS · W→Corregir para la próxima (solo notificación)

**Gate y retransmisión**
- Regenerar RIPS y retransmitir (N ocurrencias pendientes) — deshabilitado
- Regenerar RIPS y retransmitir — habilitado (0 pendientes)
- Procesando…
- Fases (3) durante el reenvío
- Fases: Consultando estado (ConsultarCUV)… → Regenerando RIPS con las correcciones… → Retransmitiendo al MUV…
- Nota fija: “El motor local revalida antes de reenviar; se consulta el estado (ConsultarCUV) para no duplicar el envío.”

## B · Estados del panel y contextos de render

- Header: “Rechazo del MUV · N códigos de rechazo · M ocurrencias · K notificaciones” + “x de y ocurrencias resueltas”
- Contexto A — factura RECHAZADA·MUV: panel completo (reemplaza el “Reintentar” plano)
- Contexto B — factura VALIDADA con notificaciones: bloque “Notificaciones del MUV (validó igual…)” bajo la acción del ciclo
- Contexto C — RECHAZADA·DIAN: NO usa este panel — botón plano “Reintentar timbrado” (error de timbrado, no de RIPS)
- Tarjeta 100% resuelta: fondo atenuado + “✓ N resueltas” (o badge de la vía si es única)

## C · Catálogo completo — 17 códigos (copies reales del prototipo)

### MUV-AUTH
`Rechazo` · `Técnico` · `Toda la factura`

> Las credenciales del MUV (SISPRO) están vencidas — no es un error de la factura. SIN VÍA EN LA APP AÚN: falta la pantalla de configuración de credenciales (rol admin); queda documentado para revisión.

- MUV: “LoginSISPRO: usuario o token no autorizado.”
- Se corrige en: Configuración · credenciales SISPRO (pantalla pendiente)
- CTAs:  Documentar para revisión, vía documentada 
- **Vía**: SIN VÍA EN LA APP — CTA “Documentar para revisión” (honestidad: no se simula)
- Ocurrencias de ejemplo:
  - Toda la factura

### MUV-TIMEOUT
`Rechazo` · `Técnico` · `Toda la factura`

> El envío se interrumpió y el resultado es DESCONOCIDO para el documento completo. Nunca se reenvía a ciegas: primero se consulta el estado — si ya hay CUV, el 'error' era un éxito.

- MUV: “Sin respuesta del servicio (timeout después de CargarFevRips).”
- Se corrige en: Transmisión (idempotencia) — documento completo
- CTAs:  Consultar estado (ConsultarCUV) 
- **Vía**: Editor CONFIRMAR · “Consultar el estado en el MUV (ConsultarCUV) antes de cualquier reenvío.” → “Sin CUV registrado: el envío interrumpido NO quedó aplicado — listo para retransmitir.”
- Ocurrencias de ejemplo:
  - Toda la factura

### RVG04
`Rechazo` · `Sistema (estructura)` · `Toda la factura`

> El RIPS generado tiene un tipo de dato inválido. Es un BUG del generador que afecta el DOCUMENTO COMPLETO — regenerarlo corrige todas las órdenes de una vez (ya quedó reportado al equipo).

- MUV: “El campo consecutivo no corresponde al tipo de dato esperado (numérico).”
- Se corrige en: Sistema (generador del RIPS) — sin acción de captura
- CTAs: Por familia: Regenerar RIPS
- **Vía**: Editor CONFIRMAR · “Regenerar el RIPS desde la orden (el bug ya quedó reportado al equipo).” → “RIPS regenerado: consecutivo ”
- Ocurrencias de ejemplo:
  - Toda la factura — Dato: consecutivo: \"1.0\" (esperado: entero)

### RVC020
`Rechazo` · `Contenido` · `1 ocurrencia`

> La vía de ingreso 09 no existe en la tabla del RIPS. Afecta UNA orden puntual de esta factura — se corrige solo esa.

- MUV: “El código de vía de ingreso no corresponde a la tabla de referencia.”
- Se corrige en: Orden · vía de ingreso
- CTAs: Por familia: Corregir en la orden
- **Vía**: Editor OPCIONES · Vía de ingreso → [01 · Urgencias | 02 · Derivado de consulta externa | 03 · Remitido | 04 · Nacido en la institución] · sugerida: 02 · Derivado de consulta externa
- Ocurrencias de ejemplo:
  - documento:  CC 1017254896   nombre:  Jhonathan Pérez G.   orden:  ORD-2026-01301 — Dato: viaIngreso: 09 → Sugerencia: 02 · Derivado de consulta externa

### RVC063
`Rechazo` · `Catálogo` · `1 ocurrencia`

> El IUM del insumo fue actualizado en el catálogo. Afecta UNA orden (el insumo del estudio contrastado).

- MUV: “El código del medicamento no se encuentra en el catálogo CUM/IUM vigente.”
- Se corrige en: Orden · insumo (IUM)
- CTAs: Por familia: Usar código vigente
- **Vía**: Editor OPCIONES · IUM vigente → [19903911-2 (vigente) | 19903911-3] · sugerida: 19903911-2 (vigente)
- Ocurrencias de ejemplo:
  - documento:  CC 43587921   nombre:  María C. Restrepo   orden:  ORD-2026-01310 — Dato: IUM 19903911-1 → Sugerencia: 19903911-2 (vigente)

### RVC002
`Rechazo` · `Catálogo` · `Toda la factura`

> La sede que factura no aparece habilitada en REPS. Es un dato del ENCABEZADO: afecta el documento completo, no una orden — y el maestro de sedes no existe aún como pantalla. SIN VÍA EN LA APP: documentado para revisión.

- MUV: “El código del prestador no se encuentra habilitado en REPS.”
- Se corrige en: Admin · sedes (pantalla pendiente) — documento completo
- CTAs:  Documentar para revisión, vía documentada 
- **Vía**: SIN VÍA EN LA APP — CTA “Documentar para revisión” (honestidad: no se simula)
- Ocurrencias de ejemplo:
  - Toda la factura — Dato: codPrestador 110010199901

### RVC039
`Rechazo` · `Relación` · `1 ocurrencia`

> Fechas invertidas en la atención de UN usuario — se corrige esa orden.

- MUV: “La fecha de ingreso es posterior a la fecha de egreso.”
- Se corrige en: Orden · fechas de atención
- CTAs: Por familia: Corregir paciente
- **Vía**: Editor CONFIRMAR · “Invertir las fechas de la atención (ingreso ↔ egreso).” → “Fechas corregidas: ingreso 2026-07-27 · egreso 2026-07-28.”
- Ocurrencias de ejemplo:
  - documento:  CC 43587921   nombre:  María C. Restrepo — Dato: ingreso 2026-07-28 · egreso 2026-07-27 → Sugerencia: Invertir las fechas

### RVG13
`Rechazo` · `Relación` · `1 ocurrencia`

> El mismo medicamento viaja dos veces en UNA orden — quitar la línea duplicada de esa orden.

- MUV: “Registro de medicamento duplicado (mismo código y fecha).”
- Se corrige en: Orden · insumos
- CTAs: Por familia: Corregir paciente
- **Vía**: Editor CONFIRMAR · “Quitar la línea duplicada del medicamento.” → “Duplicado eliminado: IUM 19903911-2 queda ×1.”
- Ocurrencias de ejemplo:
  - documento:  CC 43587921   nombre:  María C. Restrepo   orden:  ORD-2026-01315 — Dato: IUM 19903911-2 ×2 · 2026-07-27

### RVC036
`Rechazo` · `Cruce con la FEV` · `Toda la factura`

> La FEV timbrada dice copago $11.500 y el RIPS suma $0. Es un cuadre del DOCUMENTO COMPLETO (encabezado FEV vs suma de TODOS los detalles): la FEV es inmutable — corregir el RIPS o anular con NC total y refacturar.

- MUV: “El valor del pago moderador de la factura no coincide con la suma de los detalles del RIPS.”
- Se corrige en: RIPS ↔ FEV (pago moderador) — documento completo
- CTAs: Por familia: Corregir RIPS (la FEV está bien) + Anular y refacturar (NC total)
- **Vía**: Editor CONFIRMAR · “Corregir el pago moderador del RIPS tomándolo de la FEV.” → “RIPS corregido: copago $0 → $11.500 (fuente: FEV timbrada).”
- Ocurrencias de ejemplo:
  - Toda la factura — Dato: FEV: $11.500 · RIPS: $0 → Sugerencia: Corregir el RIPS (la FEV está bien)

### RVC025
`Rechazo` · `Verificación externa` · `1 ocurrencia`

> MIPRES no reconoce el ID de la prescripción de UNA orden. Si fue un typo se corrige aquí; si la prescripción no existe, es gestión externa (disputa).

- MUV: “El identificador MIPRES no se encuentra registrado.”
- Se corrige en: Orden · ID MIPRES
- CTAs:  Corregir ID MIPRES ,  Marcar en disputa, vía disputa 
- **Vía**: Editor TEXTO · ID MIPRES · inicial: 20260731123456
- Ocurrencias de ejemplo:
  - documento:  CC 9012457831   nombre:  Rosa Elvira Toro   orden:  ORD-2026-01402 — Dato: idMIPRES 20260731123456

### RVC098
`Rechazo` · `Verificación externa` · `1 ocurrencia`

> RUAF registra al usuario como fallecido antes del servicio (+48h). Afecta a UN usuario: corregir sus fechas si están mal, o disputa si RUAF está errado.

- MUV: “La fecha del servicio es posterior a la fecha de defunción registrada más 48 horas (RUAF-ND).”
- Se corrige en: Orden · fechas de atención / RUAF
- CTAs:  Revisar fechas del servicio ,  Marcar en disputa, vía disputa 
- **Vía**: Editor TEXTO · Fecha del servicio (verificada) · inicial: 2026-07-27
- Ocurrencias de ejemplo:
  - documento:  CC 9012457831   nombre:  Rosa Elvira Toro — Dato: servicio 2026-07-27 · defunción RUAF 2026-07-20

### RVC018
`Notificación · No bloquea` · `Notificación` · `1 ocurrencia`

> CUPS 873423 dos veces el mismo día en UNA orden: el MUV validó igual, pero lo observa. Si es bilateral legítimo, documentarlo; si fue doble captura, corregir en la próxima.

- MUV: “El mismo procedimiento se informa más de una vez para el mismo usuario en el mismo día.”
- Se corrige en: Orden · estudios
- CTAs: Por familia: Corregir para la próxima (solo notificación)
- **Vía**: Editor CONFIRMAR · “Documentar el procedimiento bilateral (o quitar la doble captura en la próxima).” → “Marcado: bilateral documentado para la próxima factura.”
- Ocurrencias de ejemplo:
  - documento:  CC 1017254896   nombre:  Jhonathan Pérez G.   orden:  ORD-2026-01410 — Dato: CUPS 873423 ×2 · 2026-07-26

### RVC033
`Notificación · No bloquea` · `Notificación` · `1 ocurrencia`

> Dx principal Z01.8 en UN usuario: aceptado con observación. Reincidente en este convenio — revisar la captura.

- MUV: “El diagnóstico principal no debería corresponder a los códigos Z00-Z99.”
- Se corrige en: Orden · diagnóstico principal
- CTAs: Por familia: Corregir para la próxima (solo notificación)
- **Vía**: Editor CONFIRMAR · “Marcar el diagnóstico para revisión en la captura de la orden.” → “Dx principal marcado para revisión (evitar Z00-Z99 como principal).”
- Ocurrencias de ejemplo:
  - documento:  CC 1017254896   nombre:  Jhonathan Pérez G. — Dato: Dx principal Z01.8
- ⭐ Aparece TAMBIÉN en factura VALIDADA (bloque de notificaciones tras la acción del ciclo).

### RVC007
`Rechazo` · `Relación` · `3 ocurrencias · varias filas`

> Usuarios menores con Cédula de Ciudadanía — a su edad corresponde TI o RC. El MUV lo reporta POR CADA usuario afectado: son 3 correcciones (una por usuario), no una.

- MUV: “El tipo de documento no corresponde con la edad del usuario.”
- Se corrige en: Paciente (documento) — por usuario afectado
- CTAs: Por familia: Corregir paciente
- **Vía**: Editor OPCIONES · Tipo de documento → [TI · Tarjeta de identidad | RC · Registro civil] · sugerida: TI · Tarjeta de identidad
- Ocurrencias de ejemplo:
  - documento:  CC 1089345221   nombre:  Samuel Ortiz L. — Dato: CC · 9 años → Sugerencia: TI · Tarjeta de identidad
  - documento:  CC 1102938475   nombre:  Valentina Ríos M. — Dato: CC · 12 años → Sugerencia: TI · Tarjeta de identidad
  - documento:  CC 1201122334   nombre:  Emiliano Cruz P. — Dato: CC · 4 años → Sugerencia: RC · Registro civil
- 🟢 Vía masiva: “Aplicar la sugerencia a las 3 pendientes”

### RVC016
`Rechazo` · `Catálogo` · `2 ocurrencias · varias filas`

> El CUPS 873421 fue derogado; el vigente es 873423. Afecta 2 ÓRDENES de 2 usuarios distintos — la corrección es la misma, se puede aplicar a todas de una vez.

- MUV: “El código CUPS 873421 no se encuentra vigente para la fecha de la atención.”
- Se corrige en: Orden · estudio (CUPS) — por servicio afectado
- CTAs: Por familia: Usar código vigente
- **Vía**: Editor OPCIONES · CUPS vigente → [873423 (vigente) | 873430] · sugerida: 873423 (vigente)
- Ocurrencias de ejemplo:
  - documento:  CC 43587921   nombre:  María C. Restrepo   orden:  ORD-2026-01188    — Dato: CUPS 873421 → Sugerencia: 873423 (vigente)
  - documento:  CC 71456982   nombre:  Jorge Andrés Gil   orden:  ORD-2026-01243   c — Dato: CUPS 873421 → Sugerencia: 873423 (vigente)
- 🟢 Vía masiva: “Aplicar la sugerencia a las 2 pendientes”

### RVC004
`Rechazo` · `Cruce con la FEV` · `Toda la factura`

> El RIPS dice FERIS-00007 y la factura timbrada FERIS-000007. Es un error del DOCUMENTO COMPLETO (una sola corrección arregla los 210 usuarios): la FEV es inmutable — si el dato bueno es el suyo, se corrige el RIPS; si no, NC total y refacturar.

- MUV: “El número de la factura del RIPS no coincide con el número de la factura electrónica.”
- Se corrige en: RIPS ↔ FEV (encabezado del documento)
- CTAs: Por familia: Corregir RIPS (la FEV está bien) + Anular y refacturar (NC total)
- **Vía**: Editor CONFIRMAR · “Corregir el número de factura en el RIPS tomándolo de la FEV.” → “RIPS corregido: FERIS-00007 → FERIS-000007 (fuente: FEV timbrada).”
- Ocurrencias de ejemplo:
  - Toda la factura — Dato: RIPS: FERIS-00007 · FEV: FERIS-000007 → Sugerencia: Corregir el RIPS (la FEV está bien)

### RVG11
`Rechazo` · `Verificación externa` · `Toda la factura`

> RETHUS no reconoce a la profesional. OJO al alcance: firma 12 órdenes de esta factura — cambiarla o resolver la inscripción impacta las 12 (una sola decisión, no 12).

- MUV: “El profesional con documento 43125678 no se encuentra inscrito en RETHUS.”
- Se corrige en: Orden · médico asignado (12 órdenes de la misma profesional)
- CTAs: Por familia: Corregir dato + Marcar en disputa
- **Vía**: Editor OPCIONES · Profesional asignado → [Dr. Luis Peña · CC 71234567 | Dra. Carolina Duque · CC 52987654] · sugerida: Dr. Luis Peña · CC 71234567
- Ocurrencias de ejemplo:
  - Toda la factura — Dato: CC 43125678 · Dra. Ana Restrepo — firma 12 órdenes → Sugerencia: Verificar registro o cambiar profesional

## Reglas transversales de copy

- Estados de resolución por ocurrencia (badges): **✓ Corregida · En disputa · Vía NC total · Documentado (revisión)** — siempre con la línea «↳ detalle de la resolución».
- Cada error se **traduce** (nunca se muestra solo el crudo), declara su **ámbito** y ofrece **su vía** — jamás un «Reintentar» genérico.
- Honestidad: **MUV-AUTH** y **RVC002** no tienen vía en la app aún; su única CTA es «Documentar para revisión» (ver §5 del doc de taxonomía).

## Relacionado

- [[Errores del envío del RIPS — taxonomía y opciones de resolución (UX)]] — el diseño y las decisiones.
- [[Ciclo de vida de la FEV — estados y operaciones asíncronas]] — dónde vive el panel en el ciclo.
- [[Pruebas con usuarios — guion de tareas (facturación)]] — T5/T6 ejercitan estas variantes.