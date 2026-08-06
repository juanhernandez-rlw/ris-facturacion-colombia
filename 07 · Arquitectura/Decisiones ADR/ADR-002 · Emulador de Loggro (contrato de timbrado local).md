---
tipo: adr
id: ADR-002
estado: propuesta
fecha: 2026-07-22
decisores: [Juan Hernández (edenmed)]
relacionado: ["[[ADR-001 · Cómputo del CUFE y custodia de la clave técnica]]", "[[Loggro — API de facturación electrónica]]", "[[Ciclo de vida de la FEV — estados y operaciones asíncronas]]"]
etiquetas: [adr, loggro, emulador, timbrado, soap, pruebas, por-confirmar]
---

# ADR-002 · Emulador de Loggro (contrato de timbrado local)

> [!warning] Estado: propuesta · **arranque implementado**, transporte SOAP diferido (Fase 2)
> El emulador **in-proceso** ya está implementado y verificado en el repo hermano `generador-rips`. El contrato **codifica supuestos** que deben confirmarse con Loggro (las 3 preguntas abiertas). **No sustituye** el ambiente de pruebas real de Loggro/DIAN (Regla §1.1: no asumir lo no verificado).

## Contexto
- **Necesidad:** poder **mapear datos y ejercer el flujo** de integración con Loggro **sin depender de acceso al sandbox real**, que hoy no tenemos ni está confirmado (ver [[Loggro — API de facturación electrónica]] «A confirmar #4» y las 3 preguntas abiertas para Servicio al Cliente).
- **Contrato SOAP verificado en la doc pública (2026-07-22):** es **SOAP** (WSDL, `application/xml`), sobre `<GenerarDocumentoElectronico><zipXmlBase64>…`; respuesta `<RespuestaGeneracionDocumento>` con `idDocumento, numero, prefijo, tipoDocumento, documentoProcesado`; **`zipXmlBase64` es un ZIP en Base64** (no el XML plano); la consulta devuelve **XML + PDF + QR** (Base64). Dos ambientes (pruebas/producción), URLs por Servicio al Cliente, host de pruebas de ejemplo `feprb.loggro.com`. El portal `developer.loggro.com` lo presenta con fachada OpenAPI 3.0, pero el transporte es SOAP.
- **Restricción del repo:** `generador-rips` es una **SPA Vite + React puramente frontend** (sin backend, sin SOAP/XML/UBL) y **la app aún NO genera el UBL**. Montar un servidor SOAP real ahora sería **prematuro** (introduce backend + dependencias pesadas para un cliente —el generador de UBL— que todavía no existe).
- **Herencia:** el ADR-001 ya definió la **frontera intercambiable** del cómputo del CUFE (`app-computa ↔ delegar-a-Loggro`). Este ADR la extiende a **todo el timbrado**.

## Decisión
Enfoque **por capas**, con un puerto estable y el transporte intercambiable:

1. **Puerto `ProveedorTimbrado`** (interfaz) como frontera. La app programa contra él, no contra Loggro.
2. **Fase 1 (ahora) · `EmuladorLoggro` in-proceso.** Reutiliza `cufe.ts` (recomputa y **auto-verifica** el CUFE), y `numeracion.ts`; **porta la máquina de estados y el código de error `AAG04`** del prototipo `prototipo-convenio-contrato-orden.html` (que ya simulaba este ciclo en el navegador) a **código de dominio reutilizable y testeable**; valida la entrada con **Zod**; simula escenarios (**aceptación / rechazo DIAN / contingencia**); y guarda en memoria para la **consulta** (XML/PDF/QR emulados).
3. **Fase 2 (después) · `AdaptadorLoggroSOAP`** detrás del **mismo puerto** (WSDL de `feprb`/producción), cuando exista el generador de UBL. Se reutiliza el emulador de dominio; solo se le antepone la fachada SOAP/ZIP/HTTP.
4. **Alcance = pierna tributaria (Loggro).** El **MUV** (RIPS → CUV) queda fuera; sería un **puerto/emulador hermano** (ver [[Ciclo de vida de la FEV — estados y operaciones asíncronas]]).

> [!success] Implementado y verificado (2026-07-22) en `generador-rips`
> - `src/lib/timbrado/puerto.ts` — contrato (tipos + esquema Zod de entrada); cada campo anotado **[CONF]** (verificado en la doc) vs **[SUP]** (supuesto por-confirmar).
> - `src/lib/timbrado/emulador-loggro.ts` — el emulador in-proceso.
> - `tools/emulador-loggro.demo.ts` — **14 verificaciones ✅**: contrato, `CUFE del emulador == calcularCUFE(datos)`, escenarios (AAG04, contingencia) y **guardias** de nuestro lado (`EMU-CUFE`, `EMU-DT2`, `EMU-VAL`). `tsc --noEmit` limpio.
> - Correr (mismo patrón que `test:cufe`, aún **sin script** en `package.json`):
>   `node_modules/.bin/esbuild tools/emulador-loggro.demo.ts --bundle --platform=node --format=esm --alias:@=./src --outfile=tools/.emulador-loggro.demo.mjs && node tools/.emulador-loggro.demo.mjs`

## Valor: garantizado vs condicionado
El emulador tiene dos clases de valor, y la honestidad está en no mezclarlas:

- **✅ Garantizado — nuestro lado, con fidelidad total** (no depende de Loggro): construcción del documento, empaquetado, **cómputo del CUFE** (ya verificado contra el Anexo v1.9), presencia de la **extensión DT2**, la **máquina de estados** y el manejo de **errores/rechazos**.
- **⚠️ Condicionado — comportamiento de Loggro, hoy supuesto [SUP]:** que Loggro acepte **nuestro** CUFE, aplique la **firma XAdES-EPES**, **preserve la `UBLExtension` del DT2**, y devuelva estas formas exactas. → Son las **3 preguntas para Loggro**.

## Supuestos marcados (a confirmar con Loggro)
| Elemento del contrato | Estado |
|---|---|
| `<RespuestaGeneracionDocumento>`: `idDocumento/numero/prefijo/tipoDocumento/documentoProcesado` | **[CONF]** |
| `zipXmlBase64` = ZIP(Base64) con el UBL · consulta devuelve XML+PDF+QR | **[CONF]** |
| Transporte SOAP (WSDL, `application/xml`) | **[CONF]** |
| ¿El **CUFE** lo pone la app o Loggro? (enlaza ADR-001 #13) | **[SUP]** |
| ¿Quién aplica la **firma XAdES-EPES**? | **[SUP]** |
| ¿Loggro **preserva** la `UBLExtension` de salud (DT2)? | **[SUP]** |
| Códigos/mensajes de error y forma exacta del acuse | **[SUP]** |

## Alternativas consideradas
- **Servidor SOAP local completo *ahora*.** Descartada por prematura: mete backend + deps (soap/xml/jszip/servidor) en un repo frontend para un cliente (generador UBL) inexistente. **Reprogramada como Fase 2** detrás del mismo puerto.
- **Mock trivial "siempre OK".** Descartada: validaría contra una fantasía y no ejerce nuestro lado. El emulador **valida de verdad** (Zod + recálculo de CUFE + presencia DT2).
- **Esperar el sandbox real de Loggro.** Descartada como bloqueante: no hay acceso ni respuesta aún; el emulador **desbloquea** el desarrollo sin comprometer la verificación final.

## Consecuencias
**Positivas:**
- Desbloquea el desarrollo y el **mapeo de datos** sin depender de Loggro.
- **Blinda nuestro lado** (el CUFE se auto-verifica en cada timbrado).
- **Formaliza el contrato como código** y **porta** la lógica del prototipo a dominio testeable.
- Camino a SOAP **sin reescritura** (mismo puerto).

**Negativas / riesgos:**
- El emulador **codifica supuestos** → riesgo de divergencia con el Loggro real justo en los puntos abiertos (CUFE #13, preservación DT2). **Mitigación:** campos **[SUP]** explícitos + plan **record & replay**.

## Cómo se confirma / cierra
- Responder las **3 preguntas** a Servicio al Cliente de Loggro: (1) sandbox por API para iterar; (2) protocolo SOAP + contenido del ZIP; (3) CUFE + firma + preservación DT2.
- Con acceso real: **capturar peticiones/respuestas reales de `feprb`** y convertirlas en *fixtures* (**record & replay**) → el emulador deja de codificar supuestos y pasa a **contrato dorado** de regresión.
- Al confirmar: ajustar los campos **[SUP]**, promover este ADR a `aceptada`, e implementar la **Fase 2** (`AdaptadorLoggroSOAP`).

## Relacionado
- [[ADR-001 · Cómputo del CUFE y custodia de la clave técnica]] · [[Loggro — API de facturación electrónica]] · [[Ciclo de vida de la FEV — estados y operaciones asíncronas]]
- Implementación: `generador-rips/src/lib/timbrado/` (`puerto.ts`, `emulador-loggro.ts`) + `tools/emulador-loggro.demo.ts`.
