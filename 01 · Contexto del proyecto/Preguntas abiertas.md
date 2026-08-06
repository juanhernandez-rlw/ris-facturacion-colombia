---
tipo: contexto
estado: vivo
actualizado: 2026-08-06
etiquetas: [pregunta-abierta]
---

# Preguntas abiertas

Preguntas cuya respuesta afecta el diseño. Se resuelven enlazando a la fuente que las contesta.

| # | Pregunta | Área | Estado | Resuelta por |
| --- | --- | --- | --- | --- |
| 1 | ¿Qué debe hacer la app exactamente, y qué queda por fuera? | contexto | abierta |  |
| 2 | ¿Quiénes van a usar la app y qué puede hacer cada uno? | dominio | abierta |  |
| 3 | ¿Qué normas de seguridad va a cumplir la app (por ejemplo, ISO 27001)? | seguridad | abierta |  |
| 4 | ¿Qué datos del paciente (RIPS/HCE) se guardan dentro de la app y cuáles solo se envían sin guardarlos? | modelo-datos | abierta |  |
| 5 | ~~Conseguir DT1 v002~~ → **resuelta**: DT1 v002 descargado y confirmado | normativo | resuelta | [[SISPRO — Micrositio FEV-RIPS]] |
| 6 | Nuestra copia (transcripción) de los campos tiene errores: ¿cómo los corregimos comparándola con los documentos oficiales DT1 y DT2? (~~celdas duplicadas en `numNota`~~ → **resuelto**: `numNota` (T04) lo genera el facturador y = nº reportado a DIAN, DT1 v002; residual: "Campos FEV-salud" y "Soportes de cobro") | modelo-datos | parcial | [[Notas crédito y débito (NC · ND) — flujo, campos y reglas]] |
| 7 | Para cada campo del RIPS, ¿de dónde saca la app ese dato y cómo se captura? (el propio documento lo marca "en proceso") | modelo-datos | abierta | [[Facturación RIS - Colombia]] |
| 8 | El formato oficial nuevo (JSON v002) trae campos que en nuestra lista no aparecen: ¿los agregamos al mapa? (`CIE-11`, `causaMotivoAtencion`, `codigoVIDA`, `codPaisOrigen`) | modelo-datos | abierta | [[SISPRO — Micrositio FEV-RIPS]] |
| 9 | Nuestras listas de valores permitidos no coinciden con las oficiales (por ejemplo `tipoUsuario`): ¿qué hay que ajustar para usar la lista oficial `.gc`? | modelo-datos | abierta | [[SISPRO — Micrositio FEV-RIPS]] |
| 10 | ~~Tablas de referencia vigentes~~ → **resuelta:** 20 tablas vivas capturadas; `tipoUsuario`=13 ✓. Residual: cobertura 16/17 es lado XML → confirmar en DT2 | modelo-datos | parcial | [[Tablas de referencia vigentes (SISPRO) — enums del RIPS]] |
| 11 | El documento oficial DT1 parece traer errores: ¿los confirmamos al cruzar los datos? (llaves duplicadas, `vrServicio` de consultas en 0–10, `codigoVIDA` sin comillas) | modelo-datos | abierta | [[Preparación del cruce — DT1 v002 (cambios, erratas, tablas)]] |
| 12 | ¿Una orden queda atada a **un solo contrato** (y mezclar contratos ⇒ varias órdenes/facturas)? La FEV va a un adquiriente con una sola cobertura/modalidad. | flujo | **por-validar** (usuario) | [[Dónde vive cada campo — FEV × RIS]] |
| 13 | ¿Quién computa el **CUFE / `SS-CUFE`** — el RIS o Loggro? (usa la **clave técnica** de la resolución de numeración) | integración | abierta (Loggro) | [[Loggro — API de facturación electrónica]] |
| 14 | Loggro: ¿**preserva las `UBLExtension` personalizadas** (extensión de salud del DT2) al firmar y transmitir? | integración | abierta (Loggro) | [[Loggro — API de facturación electrónica]] |
| 15 | Loggro: ¿**soporta el perfil salud** (`SS-CUFE`/`SS-CUDE`…) o solo FEV convencional? | integración | abierta (Loggro) | [[Loggro — API de facturación electrónica]] |
| 16 | Loggro: **autenticación** del producto "Documentos Electrónicos" y **ambiente de pruebas**. | integración | abierta (Loggro) | [[Loggro — API de facturación electrónica]] |
| 17 | **Casos "sin contrato"** (particular, SOAT, urgencias, tutela, ADRES… — 7 de `facturaSinContrato`): diseñar el **flujo aparte**, incl. tarifa particular. | flujo | **aplazada** (flujo futuro) | [[Diccionario de construcción de la FEV en salud]] |
| 18 | En el formulario de orden, ¿el **diagnóstico (CIE-10)** y la **vía de ingreso** ya están entre los 6 dropdowns de "Información del estudio" o hay que **agregarlos**? | front | **por-validar** (Figma/usuario) | [[Inventario del formulario de Orden × RIPS-FEV]] |
| 19 | **Impuestos en salud:** reglas de **IVA** (excluido/exento/gravado) por tipo de estudio → cuándo aplica `TaxTotal`. | facturación | abierta | [[Diccionario de construcción de la FEV en salud]] |
| 20 | **CUCON:** ¿cómo y cuándo se obtiene del **SIIFA**? (obligatorio para radicar desde jul-2026; gracia para FOMAG) | integración | abierta | [[Dónde vive cada campo — FEV × RIS]] |
| 21 | **Multiusuario** y **modalidades ≠ evento** (cápita / PGP): ¿entran en el alcance del prototipo/modelo? | alcance | abierta | [[Diccionario de construcción de la FEV en salud]] |
| 22 | **Valores vigentes** de cuota moderadora / copago: desde **2026** la referencia es **UVB** (no SMLMV). ¿Traemos los montos/topes del año en curso para el cálculo del recaudo en el RIS? | facturación | abierta | [[Acuerdo 260 de 2004 — Cuotas moderadoras y copagos]] |
| 23 | **Contraste / insumo:** ¿va como **línea propia** (medicamento CUM/IUM) o **bundled** en el precio del CUPS "contrastado"? ¿Lleva **recaudo propio** o el recaudo es solo del estudio? | facturación | por-validar | [[Insumos (medicamentos y otros servicios)]] |
| 24 | **Regla recaudo × tipo de usuario:** ¿quién paga **copago** vs **cuota moderadora** según `tipoUsuario` (y tipo de servicio)? Propuesta actual (por validar contra Acuerdo 260 art. 5–9): contributivo→cuota, subsidiado→copago, ARL/SOAT/particular→no aplica. | facturación | por-validar | [[Cuota moderadora y copago (recaudo del usuario)]] |
| 25 | **D1 · Nivel del flag "requiere autorización":** hoy `reqAut` vive en el **Convenio** (`convenio.schema.json`); la sesión 2026-08-03 lo ubica en el **Contrato** (switch en admin, T11). ¿Cuál es el nivel correcto? | modelo-datos | por-validar (usuario) | [[Sesión 2026-08-03 — Contratos, modalidades y mejoras (revisión)]] |
| 26 | **D4 · Condiciones de pago por contrato (hermana de D1):** ¿un mismo pagador negocia **forma/medio/plazo** de pago distintos por contrato (p. ej. evento a 60 días vs PGP mensual anticipado)? Hoy `forma`/`medio`/`plazo`/`iva`/`ret` viven en el **Convenio** y los contratos heredan — mismo patrón que cobertura/modalidad antes de A-04 → RF-01. Dato: el backend aún **no persiste** estos campos (solo-UI del sandbox) → moverlos de nivel cuesta poco ahora. | modelo-datos | por-validar (usuario) | [[Dónde vive cada campo — FEV × RIS]] |
| 27 | **¿El recaudo del contrato aplica a TODOS sus estudios?** Hoy el copago/cuota es un parámetro **único del contrato** (varía solo por nivel 1/2/3) y el sidebar de contrato lo presenta como si aplicara a cualquier CUPS. La norma dice que **no**: RVC084 del DT1 exige «No aplica pago moderador» en finalidades de **P y M / materno-perinatal** — y es validación de **rechazo** en el MUV, no notificación (hallazgo **R-01** de la hoja de validación). Preguntas al cliente: (a) ¿qué finalidades/servicios quedan **exentos** en su operación?, (b) ¿hay estudios con recaudo **distinto** dentro de un mismo contrato o basta un valor por contrato + lista de exentos?, (c) ¿la exención se resuelve por la **finalidad** de la orden o hay que marcarla por CUPS en el contrato?, (d) **¿la cuota moderadora se cobra una vez por orden o una por cada examen?** Si una orden trae 3 estudios, ¿son 3 cuotas o una sola por la atención? Cambia el cálculo y hoy `recaudoDe()` lo resuelve por línea, sin respaldo verificado (surge al revisar si el recaudo debería vivir en cada estudio — el parámetro NO: la cuota es fija por nivel de IBC y el copago tiene topes por evento y anuales que no caben en una línea de tarifa) | facturación | por-validar (cliente) | [[Recaudo — hoja de validación (Acuerdo 260, por validar)]] |
| 28 | **¿Qué hace el perfil «Facturador»?** Se agregó el rol a Eden Management en el admin (`mgmt_biller`, 2026-08-06) porque el ciclo de facturación necesita un responsable distinto del recepcionista y del administrador. Falta definir sus permisos: ¿audita órdenes y envía pre-facturas?, ¿timbra ante la DIAN y transmite al MUV?, ¿puede emitir NC/ND y responder glosas?, ¿ve tarifas y contratos o solo la bandeja?, ¿edita el maestro de convenios/contratos (hoy vive en el Admin panel) o solo lo consulta? Ojo: es un rol NUEVO del proyecto Colombia — no existe en el Admin real, así que hay que crearlo también del lado de la plataforma. | dominio | por-validar (cliente) | [[Sesión 2026-08-03 — Contratos, modalidades y mejoras (revisión)]] |

> [!note] Sobre la redacción
> Las preguntas **abiertas** se reformularon en lenguaje simple (2026-07-16). Los términos técnicos originales (nombres de campo, documentos, códigos) se conservan **entre paréntesis**; no se cambió ningún dato, estado ni enlace de fuente. Las filas ya resueltas (#5, #10) se dejaron tal cual.
>
> **Filas #12–21 (2026-07-19):** surgen del trabajo de facturación FEV y del flujo **Convenio → Contrato → Orden**. Estados nuevos: `por-validar` (con el usuario), `abierta` (con Loggro / fuente), `aplazada` (flujo futuro). La #12 es la que quedaste de revisar.
>
> **Fila #28 (2026-08-06):** el rol **Facturador** se agregó al admin sin permisos definidos: la UI ya lo ofrece pero nadie ha dicho qué puede hacer. Es rol nuevo del proyecto (no existe en el Admin real), así que la respuesta implica también crearlo en la plataforma.
>
> **Fila #27 (2026-08-06):** surge de revisar el **tab Recaudo del sidebar de contrato** en el admin: la UI afirma implícitamente que el copago/cuota aplica a todo el contrato, y eso contradice **RVC084** (rechazo del MUV). Va junto con la **#23** (¿el insumo/contraste lleva recaudo propio?) y la **#24** (qué figura paga cada `tipoUsuario`): las tres se validan en la misma conversación, porque definen el mismo cálculo. Mientras tanto **no se codifica** la exención (Regla §1.1: no inventar) — la hoja de validación sigue en `por-validar` con sus D1/D2.
>
> **Filas #25–26 (2026-08-04):** decisiones de **nivel Convenio vs Contrato**, para validar juntas con Jeisson: la #25 es la **D1/T11** de la sesión 2026-08-03 (aún sin fila propia hasta hoy); la #26 surge del PRD de convenios/contratos y los wireframes del sidebar (2026-08-04). Si la respuesta a la #26 es "sí", los campos de pago bajan al Contrato igual que cob/mod (RF-01).
