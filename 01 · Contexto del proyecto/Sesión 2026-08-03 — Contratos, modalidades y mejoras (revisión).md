---
tipo: contexto
estado: vivo
actualizado: 2026-08-03
etiquetas: [sesion, contratos, modalidad-pago, requisitos]
---

# Sesión 2026-08-03 — Contratos, modalidades de pago y mejoras

Notas de sesión (Juan Raúl · Jeisson) **revisadas contra el código, el modelo y la
norma**. No es transcripción cruda: cada punto se marca según su estado de verdad
y al final queda una **lista de tareas** solo con lo accionable.

**Leyenda:** ✅ verificado contra código/modelo/norma · ⚠️ tensión con el modelo
actual (a reconciliar) · ✳️ requisito nuevo (no existe hoy) · ℹ️ contexto (no es
tarea) · ⛔ descartado (logística/fuera de alcance).

---

## 1 · Estructura de convenios y contratos

- ✅ Convenio agrupa varios contratos; cada contrato tiene estudios y **tarifas** propias. Coincide con el modelo (convenio → contratos → `tarifa[]` por CUPS).
- ✅ CUPS e insumos se consumen del **catálogo SISPRO**; no se puede crear estudio/contrato/insumo sin CUPS/IUM válido (typeahead contra el catálogo). Verificado.
- ⚠️ "Dentro de un contrato coexisten **múltiples tarifas** (contributivo nivel 1/2/3, subsidiado, planes distintos); ejemplo con **34 variaciones**." Hoy el modelo fija **una cobertura y una modalidad por contrato**, y la tarifa es una lista **por CUPS** (una por código). Que la tarifa varíe por **nivel/régimen dentro del mismo contrato** NO está soportado y **choca** con el supuesto "un contrato = una cobertura/modalidad" (ver [[Dónde vive cada campo — FEV × RIS]] y [[Preguntas abiertas]] #12). → decisión de modelo pendiente.

## 2 · Mejoras en contratos (todas útiles)

- ✳️ **Ver los CUPS pactados desde el contrato.** Hoy el contrato guarda `tarifa[]` con CUPS pero no hay una vista que los liste. Accionable.
- ✳️ **Descargar informe de servicios pactados por contrato** (CUPS · servicio · frecuencia) para cruces con **notas técnicas de PGP**. Jeisson lo necesita para auditoría e indicadores. Accionable.
- ✳️ **Editar contrato existente para agregar CUPS**, restringido a **perfil admin**. Hoy hay que crear un contrato nuevo → retrasos de **2-3 días** en facturación por un código faltante. Alta prioridad (dolor operativo real).
- ✳️ **Tarifa institucional/propia por CUPS dentro de un mismo contrato.** Algunos contratos mezclan tarifa SOAT con institucional para procedimientos especiales. Hoy la tarifa no lleva "fuente/tipo" por línea. Accionable (cambio de modelo menor: campo por línea de tarifa).

## 3 · Resolución 948 y parametrización RIPS

- ✅ **Res. 948 deprecó campos**; contratos de prueba creados antes fallan. **Confirmado en esta sesión de trabajo**: la cobertura `01` quedó retirada (→ 16 UPC Contributivo / 17 UPC Subsidiado) y rompía la creación de órdenes; ya se corrigió el seed. Queda **auditar el resto** de datos pre-948. Ver [[Resolución 948 de 2026]].
- ✳️ **Género: se eliminó "indeterminado"** (solo M/F); aparece en sistemas pero el validador del MinSalud lo rechaza. El código de la app ya usa `"F" | "M"`; falta **verificar catálogos/forms del admin** para que no ofrezcan la opción. Accionable (verificación).
- ⚠️/futuro **CIE-10 abierto**: pendiente cruzarlo con CUPS y género (la auditoría ya compara dx↔CUPS de forma laxa). Útil como validación futura.
- ℹ️ **CIE-11**: campos presentes pero **no obligatorios aún** (transición ~próximo año). Contexto, no tarea hoy.
- ℹ️ "Agentes corren constantemente para revisar documentación y detectar errores RIPS." Contexto de su proceso (equivale a nuestra suite de conformancia del motor). No es tarea.

## 4 · Flujo de creación de órdenes

- ✅ El **pagador (convenio) filtra los tipos de usuario**. Coincide (`convenio.tipoUsuarios`). Matiz: la sesión dice "solo aparecen tipos que **tienen un contrato creado**" — hoy filtra por `tipoUsuarios` del convenio, **no** por "tiene contrato". Verificar si se requiere ese refinamiento.
- ✅ **Nivel de contribución** se asigna **a la orden, no al paciente** (puede cambiar entre órdenes). Coincide con el modelo.
- ✅ **Zona territorial y nivel** se dejan abiertos al usuario (variables en el tiempo). Coincide (municipio/departamento abiertos).
- ✅ **Médico tratante: documento vinculado al RETHUS, traído del perfil del usuario en el admin.** Confirma la dirección del trabajo en curso: el documento del médico debe salir del usuario del admin (hoy se autocompleta desde el directorio; falta el campo **estructurado de documento en el form de creación de usuarios del admin** + exponerlo por API). Ver [[Preguntas abiertas]].
- ✅ Paciente se puede crear desde la misma orden (primera vez). Coincide.
- ✳️ **Adjuntos** (autorizaciones, órdenes médicas, consentimientos, estudios previos) con **control de visibilidad** por parte del *front desk* hacia médico y paciente. La visibilidad por rol **no existe hoy**. Accionable.
- ✅/verificar **Código de autorización configurable desde el contrato (switch admin).** Hoy `reqAut` vive a nivel **convenio**; la sesión lo ubica en el **contrato**. Verificar el nivel correcto.

## 5 · Agenda y facturación

- ✅ Agenda por **sucursal** (Sabaneta, Medellín, Poblado) y sala; no bloquea agendar encima/fuera de horario, lo **indica visualmente**. Coincide.
- ✅ Flujo: órdenes finalizadas → **auditoría** → listos → **envío de prefactura**. La auditoría valida autorización, dx↔CUPS y soportes. Coincide ([[Ciclo de vida de la FEV — estados y operaciones asíncronas]]).
- ✳️ **Al auditar y salir, el sistema descarga los soportes renombrados para radicación.** Comportamiento **nuevo** (no implementado). Accionable.

## 6 · Modalidades de pago (punto crítico) 🔴

Esta sesión **resuelve** la ambigüedad que teníamos abierta ([[Preguntas abiertas]] #21). La regla de negocio, según los stakeholders, es:

- **Evento (04):** **una factura por paciente** con todos sus exámenes, se factura al día. → monousuario.
- **PGP (Pago Global Prospectivo, 02):** **una sola factura mensual multiusuario**, valor **fijo pactado**; los pacientes **no aparecen en la factura** sino en el **RIPS**; comprobantes de servicio diarios; la FEV se emite al inicio del ciclo; a los 3-6 meses se revisa la **banda de riesgo**.
- **Capitación (03):** igual al PGP pero para IPS de primer/segundo nivel (laboratorios, consultas).
- ✅ "El sistema **no contempla correctamente** estas diferencias." **Confirmado por revisión del código**: la pre-factura agrupa **solo por `(convenio, contrato)`**, ignora modalidad y paciente (`colombia-poc/sandboxes/management/src/host/prefacturaModel.ts:550`), así que hoy **generaría una factura de evento multiusuario** — que contradice "evento = 1 factura por paciente". Es el hallazgo #1 a corregir.

> Matiz normativo (verificado): la **norma no prohíbe** el multiusuario en evento; solo exige que una factura multiusuario comparta **cobertura + modalidad + contrato** (Anexo Técnico 2, Res. 948). El "evento = 1 factura por paciente" es la **regla de negocio del prestador**, no un límite del esquema. Aun así, es la regla que el sistema debe implementar.

---

## ✅ Lista de tareas (solo lo accionable, priorizado)

| # | Prioridad | Tarea | Por qué / nota |
|---|---|---|---|
| T1 | 🔴 Alta | **Modalidades de pago: distinguir evento / PGP / capitación.** Evento = 1 factura por paciente; PGP y capitación = 1 factura mensual multiusuario de valor fijo, pacientes solo en RIPS. Corregir la agrupación (hoy solo `(convenio,contrato)`) para que respete la modalidad y el paciente. | Resuelve [[Preguntas abiertas]] #21. Bug real en `prefacturaModel.ts:550`. Sesión de detalle pendiente. |
| T2 | 🔴 Alta | **Editar contrato existente para agregar CUPS** (solo admin). | Evita retrasos de 2-3 días en facturación por códigos faltantes. Dolor operativo directo de Jeisson. |
| T3 | 🔴 Alta | **Documento del médico desde el perfil del usuario (RETHUS) en el admin.** Falta el campo estructurado tipo+número en el form de creación de usuarios del admin + exponerlo por API para que la orden lo autocomplete. | Cierra el gap del "profesional tratante" (hoy resuelto solo con seed en management). |
| T4 | 🟡 Media | **Ver CUPS pactados desde el contrato** (vista de servicios del contrato). | Base para T5 y para el trabajo de auditoría. |
| T5 | 🟡 Media | **Exportar/descargar servicios pactados por contrato** (CUPS · servicio · frecuencia). | Cruces con notas técnicas de PGP; indicadores de Jeisson. |
| T6 | 🟡 Media | **Tarifa institucional/propia por CUPS dentro de un contrato** (campo fuente/tipo por línea de tarifa). | Contratos que mezclan tarifa SOAT + institucional en procedimientos especiales. |
| T7 | 🟡 Media | **Descarga de soportes renombrados al auditar y salir** (para radicación). | Comportamiento nuevo del flujo de auditoría. |
| T8 | 🟡 Media | **Control de visibilidad de adjuntos por rol** (front desk decide qué ve médico/paciente). | Requisito nuevo de la sección de adjuntos. |
| T9 | 🟢 Baja | **Género solo M/F:** verificar que catálogos/forms del admin no ofrezcan "indeterminado". | El código de la app ya usa `F`/`M`; falta verificar el admin. |
| T10 | 🟢 Baja | **Auditar datos pre-948** en seeds/contratos de prueba (más allá de la cobertura 01 ya corregida). | Campos deprecados por la Res. 948. |
| T11 | 🟢 Baja | **Verificar nivel del "código de autorización requerido"**: ¿convenio (hoy) o contrato (sesión)? y el switch en admin. | Discrepancia de ubicación a confirmar. |
| T12 | 🟢 Baja / futuro | **Validación cruzada CIE-10 ↔ CUPS ↔ género.** | La auditoría ya compara dx↔CUPS de forma laxa; profundizar. CIE-11 queda para la transición del próximo año. |

### Spec acordada: card de contrato en el sidebar del convenio (2026-08-05, para hacer luego)

Decidida con Juan al revisar la UX del detalle del convenio (relacionada con T4):

```
Resonancia magnética                    14 servicios →
CTR-2026-00123
[Póliza SOAT] [Pago por Servicio]
● Activo · vence 31 dic 2026
```

- **Nombre sin sufijo** `— {convenio} 2026` (redundante dentro del convenio; el truncado se comía el diferenciador).
- **CUCON** como segunda línea (es como el pagador/radicación referencian el contrato).
- Tags **en palabras, sin código numérico delante**: cobertura + modalidad de pago.
- **"N servicios pactados"** = CUPS únicos (no líneas de tarifa — las diferenciales inflan el conteo), clickeable → detalle del contrato en la lista de servicios. Reemplaza "Tarifa · N ítems".
- **Estado + vencimiento humanizado** en una línea (`Activo · vence 31 dic 2026`; ámbar <60 días; rojo vencido). Sin fecha de inicio (vive en el detalle). ⚠️ Requiere variante del kit `CardContract` (anotar en DS-PENDIENTES al implementar; nunca card paralela).
- **Descartado explícitamente (Juan, 2026-08-05):** el chip condicional "Tarifa por nivel" — el diferencial ya se ve en el detalle del contrato (sufijo `· Nivel N`) y la orden resuelve el precio sola.
- Fuera de la card: fecha de inicio, precio "desde $X", recaudo (→ detalle).

### Reconciliaciones de modelo (no son tareas de UI, son decisiones)
- ⚠️ **¿Un contrato puede tener tarifas por nivel/régimen (34 variaciones)?** Choca con "un contrato = una cobertura/modalidad". Definir antes de tocar el modelo de tarifas.

### Descartado (no entra como tarea)
- ⛔ Confirmar disponibilidad de Jeisson para el miércoles → **logística**, no repo.
- ⛔ "Agentes corren constantemente" y CIE-11 → **contexto/futuro**, no accionable hoy.

---

## Relacionado
- [[Preguntas abiertas]] (#21 modalidades/multiusuario · #12 FEV = una cobertura/modalidad)
- [[Mapa de flujos del sistema (para desarrollo)]] (§⑤ modalidades ≠ evento)
- [[Dónde vive cada campo — FEV × RIS]] · [[Ciclo de vida de la FEV — estados y operaciones asíncronas]]
- [[Notas crédito y débito (NC · ND) — flujo, campos y reglas]] (conciliación PGP: subejecución/sobreejecución)
- [[Resolución 948 de 2026]] · [[Pruebas con usuarios — guion de tareas (facturación)]]
