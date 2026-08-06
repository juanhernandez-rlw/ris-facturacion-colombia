---
tipo: nota
area: arquitectura
tema: facturacion
estado: verificado
fuentes: ["[[Loggro — API de facturación electrónica]]", "[[Modelo de persistencia (fusión P0 · Fase 5 · P3)]]", "[[Mapa de flujos del sistema (para desarrollo)]]"]
relacionado: ["[[Notas crédito y débito (NC · ND) — flujo, campos y reglas]]", "[[FEV-RIPS — Facturación electrónica en salud]]"]
etiquetas: [arquitectura, flujos, facturacion, estados, async, ux, verificado]
actualizado: 2026-07-22
---

# Ciclo de vida de la FEV — estados y operaciones asíncronas

> [!abstract] Qué es
> El mapa correcto del ciclo de una factura electrónica en salud. Corrige un modelo ingenuo (transiciones instantáneas): **cada paso hacia adelante es una llamada a un servicio externo — asíncrona, con latencia y resultado (éxito o rechazo)**. Fundamentado en Lineamientos v3.2, manual API Docker del MUV, y la API de Loggro. Es el sustrato sobre el que se emiten las [[Notas crédito y débito (NC · ND) — flujo, campos y reglas|NC/ND]].

## Principio: dos ejes
No basta un `estado` string. Se modela con **dos ejes independientes**:
- **A · Estado del documento** (persistente, contable): dónde está la factura en el ciclo.
- **B · Estado de la operación** (efímero, por transición): `idle → enviando/esperando` (**loading**) → `ok | error`. Es el que produce los *loading states* y las ramas de rechazo.

Mezclarlos (lo que hacía el prototipo al inicio) da un flujo irreal, sin carga ni errores.

## Diagrama de estados
```mermaid
stateDiagram-v2
  [*] --> generada
  generada --> timbrando: 1 Timbrar (Loggro/DIAN)
  timbrando --> timbrada: CUFE (ApplicationResponse OK)
  timbrando --> rechazada_dian: rechazo firma/UBL
  timbrando --> contingencia: DIAN no disponible
  rechazada_dian --> timbrando: corregir + reintentar
  contingencia --> timbrada: timbrado diferido (CUFE)
  timbrada --> transmitiendo: 2 Transmitir (MUV)
  transmitiendo --> validada: CUV
  transmitiendo --> rechazada_muv: RVC/RVG (estado=false)
  rechazada_muv --> transmitiendo: corregir RIPS + reintentar
  validada --> radicando: 3 Radicar (ERP)
  radicando --> radicada: N. de radicacion
  radicando --> error_radicacion: error portal
  error_radicacion --> radicando: reintentar

  %% ── Post-radicación · devoluciones y glosas (Res 2284/2023) ──
  radicada --> devuelta: Devolución (DE · toda la factura · 5 días háb.)
  devuelta --> radicando: subsanar + reradicar
  devuelta --> anulada: aceptar / silencio → NC total
  radicada --> glosada: Glosa (objeta ítems · 20 días háb.)
  glosada --> glosada: responder / subsanar (RE · 15 días háb.)
  glosada --> conciliada: levantada (NC parcial por lo aceptado)
  glosada --> conciliada: definitiva → conciliación (directa / Supersalud)
  radicada --> conciliada: sin objeción
  conciliada --> pagada

  %% ── Notas crédito/débito (Capa 1 · documento aparte, ref. CUFE) ──
  radicada --> anulada: NC total (anula la FEV)
  radicada --> radicada: NC parcial (↓ valor) / ND (↑ valor) · ajuste

  classDef loading fill:#1e3a8a,stroke:#3b82f6,color:#dbeafe
  classDef avance fill:#064e3b,stroke:#10b981,color:#d1fae5
  classDef rechazo fill:#3f1512,stroke:#ef4444,color:#fecaca
  classDef contingencia fill:#3b2f0a,stroke:#eab308,color:#fde68a
  classDef objecion fill:#3a2410,stroke:#f59e0b,color:#fde68a
  class timbrando,transmitiendo,radicando loading
  class timbrada,validada,radicada,conciliada,pagada avance
  class rechazada_dian,rechazada_muv,error_radicacion rechazo
  class contingencia contingencia
  class glosada,devuelta objecion
```
Los estados en gerundio (`timbrando`, `transmitiendo`, `radicando`) son los **in-flight / loading**; los rojos son ramas de excepción.

> [!note] Colores del diagrama
> 🔵 **En vuelo / loading** (`timbrando`, `transmitiendo`, `radicando`) · 🟢 **avance** (`timbrada`, `validada`, `radicada`, `conciliada`, `pagada`) · 🔴 **rechazo → corregir** (`rechazada_dian`, `rechazada_muv`, `error_radicacion`) · 🟡 **contingencia** · 🟠 **objeción del pagador** (`glosada`, `devuelta`).

**Post-radicación (Res. 2284/2023):** la ERP puede **devolver** la factura completa (causal `DE`, 5 días háb.) o **glosar** ítems (20 días); el prestador **responde** (`RE`, 15 días) y la ERP **decide** (10 días) → *levantada* (**NC parcial** por lo aceptado) o *definitiva* → **conciliación** (directa o Supersalud). Detalle en [[Requisitos funcionales — glosas y devoluciones (RF-GL)]] y [[Catálogo de causales de glosa, devolución y respuesta (Res 2284-2023)]].

### Ciclo de la nota crédito/débito (NC · ND)
Las notas son **documentos aparte** que referencian el **CUFE** de la FEV y tienen su **propio ciclo** (mismo patrón asíncrono timbrar → transmitir):
```mermaid
stateDiagram-v2
  [*] --> generada: emitir sobre FEV radicada (ref. CUFE)
  generada --> timbrada: timbrar (DIAN → CUFE de la nota)
  timbrada --> validada: transmitir MUV · con RIPS (NC parcial/ND) · SIN RIPS (NC total)
  validada --> aplicada: aplica el efecto a la FEV
  aplicada --> [*]
```
- **NC total** → la FEV queda **anulada** · **NC parcial** → **↓ valor** (≤ lo facturado) · **ND** → **↑ valor**. En todas, **pagos moderadores = 0**.
- Una **glosa aceptada** genera una **NC parcial** por el valor aceptado. Flujo, campos y códigos en [[Notas crédito y débito (NC · ND) — flujo, campos y reglas]].

## Operaciones (llamada externa · loading · éxito · error)
| # | Operación | Servicio / método | Loading (fases) | Éxito | Rechazo |
|---|---|---|---|---|---|
| 1 | **Timbrar** | Loggro → DIAN (`generarDocumentoElectronicoXML`; acuse por consulta) | *Firmando y enviando a la DIAN… → Esperando validación previa (CUFE)…* | `timbrada` + **CUFE** (ApplicationResponse OK) | `rechazada_dian` (firma/UBL) · o `contingencia` si la DIAN no responde |
| 2 | **Transmitir** | MUV MinSalud (`LoginSISPRO` → `CargarFevRips`/`CargarNC…` → `ConsultarCUV`) | *Autenticando… → Transmitiendo {FEV+RIPS}… → Validando contra BDUA/RETHUS/MIPRES…* | `validada` + **CUV** | `rechazada_muv`: `estado de transacción=false` + `ResultadosValidacion.Observaciones` (RVC/RVG) |
| 3 | **Radicar** | Portal/API de la ERP | *Radicando la cuenta ante la ERP…* | `radicada` + N.º radicación | `error_radicacion` |

## Reglas del mapeo (verificadas)
- **Asíncrono, no inmediato:** el resultado se **consulta** (`ConsultarCUV`, consulta de acuse DIAN). La UI debe mostrar **loading** con el mensaje del paso y **deshabilitar** la acción mientras corre.
- **Reanudable / idempotente:** si el proceso se interrumpe, al volver se **consulta el estado** — **no se reenvía** (evita duplicados en DIAN/MUV).
- **Rechazos de primer nivel:** DIAN y MUV **rechazan**; hay que mostrar el motivo real (ApplicationResponse / Observaciones RVC) y ofrecer **corregir + reintentar** (con **tope de reintentos**, flujo 3.1).
- **Contingencia (Cap. 6):** DIAN no disponible → **numeración de contingencia** (factura tipo 03) → **timbrado diferido** al restablecerse.
- **Delegación parcial:** paso 1 (CUFE) = pierna **Loggro**; paso 2 (CUV) = pierna de **salud de la app**. Ver [[Loggro — API de facturación electrónica]].
- **Bitácora:** cada transición registra actor · timestamp · resultado · CUFE/CUV ([[Modelo de persistencia (fusión P0 · Fase 5 · P3)|§2.6]]).

## Estado en el prototipo (2026-07-22)
Implementado en `prototipo-convenio-contrato-orden.html` (Capa 0): máquina de dos ejes (`OPS` + `iniciarOp`), loading simulado con latencia, ramas de rechazo/contingencia, reintentos y un **conmutador "simular próximo envío"** (Éxito / Rechazo / DIAN no disponible). Verificado con mock DOM headless. Pendiente: reintentos con tope, notificación async real, `conciliada`/`pagada`.

## Fuentes
- **Lineamientos técnicos v3.2** (proceso general, validación previa DIAN, dos momentos MUV, Cap. 6 Contingencia).
- **Manual API Docker MUV** (`LoginSISPRO`, `CargarFevRips`, `ConsultarCUV`, `estado de transacción`, `ResultadosValidacion.Observaciones`).
- **Loggro** (`generarDocumentoElectronicoXML`, acuse/CUFE por consulta) → [[Loggro — API de facturación electrónica]].
