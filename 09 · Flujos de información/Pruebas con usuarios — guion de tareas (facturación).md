---
tipo: flujo
area: producto
actualizado: 2026-07-31
---

# 🧪 Pruebas con usuarios — guion de tareas (facturación)

Guion de usabilidad para validar que la plataforma sirve al **flujo operativo real** de un centro de imágenes: orden → agendamiento → auditoría → pre-factura agrupada → ciclo FEV ([[Ciclo de vida de la FEV — estados y operaciones asíncronas|timbrado DIAN → MUV → radicación]]) → [[Errores del envío del RIPS — taxonomía y opciones de resolución (UX)|rechazos]] → glosas/notas.

**Principio del guion**: cada tarea dice **qué lograr en lenguaje del negocio**, nunca qué botón tocar. Si el usuario no encuentra el camino, ese es el hallazgo.

**Dónde se corre**: sandbox de management (`:4300`, bandeja + crear orden) y admin (`:4400`, convenios/usuarios), con los datos sembrados. Todo es estado en memoria: **recargar la página resetea el seed** entre participantes.

---

## Rol: facturador/a

| # | Tarea (léela tal cual) | Éxito | Qué observar |
|---|---|---|---|
| T1 | «Llegó fin de mes: factura todos los estudios de **mamografía** que estén pendientes.» | Filtra por modalidad (MG), audita, envía pre-factura y entiende la agrupación. | ¿Descubre los filtros solo? ¿Entiende por qué salieron M facturas y no una? |
| T2 | «La coordinadora pidió facturar hoy únicamente lo de **EPS Sura**.» | Filtra por convenio; llega a facturas generadas. | **Validación clave**: Sura sale en DOS facturas (dos contratos) — ¿le hace sentido o lo pelea? |
| T3 | «Cierra la facturación mensual de **Compensar (capitación)**.» | Entiende que 3 pacientes van en UNA factura y que eso es correcto. | Si busca "la factura de cada paciente", el modelo mental choca — anotarlo. |
| T4 | «Esta factura ya está generada: déjala **radicada** ante la EPS.» | Timbra (DIAN) → transmite (MUV) → radica; distingue CUFE de CUV. | ¿Los tres pasos le parecen uno solo? ¿Le estorba el orden? |
| T5 | «FERIS-000007 (210 usuarios) fue **rechazada por el MUV**: déjala lista para retransmitir.» | Resuelve las 7 ocurrencias (una a una + vía masiva + documento completo) y retransmite. | ¿Entiende el chip de ámbito ("3 usuarios" vs "toda la factura")? ¿Confía en la vía masiva? |
| T6 | «FERIS-000013 no pasó: **decide qué hacer**.» | Reconoce el error técnico (credenciales/timeout), consulta estado antes de reenviar, documenta el sin-vía. | ¿Reintenta a ciegas? |

## Rol: auditor/a de cuentas

| # | Tarea | Éxito | Qué observar |
|---|---|---|---|
| T7 | «Audita solo los estudios de la sede **Poblado** que ya tengan código de autorización.» | Filtra por sede, revisa en el modal, pasa a listos. | ¿Qué espera poder VER en la auditoría que hoy no está? (soportes, orden médica) → lista de requisitos real. |
| T8 | «La EPS **glosó $640.000** de FERIS-000009 por tarifas: gestiónala.» | Registra/responde (subsanar vs ratificar); entiende el saldo conciliado. | ¿El vocabulario (causal, ratificada) coincide con el suyo? |
| T9 | «El valor de FERIS-000004 salió mal y **ya tiene CUFE**: corrígelo.» | Entiende que la FEV es inmutable → nota crédito (parcial o total + refacturar). | Todos buscan "editar factura" — medir cuánto tarda en aceptar el modelo NC. |

## Rol: recepción / asistencial

| # | Tarea | Éxito | Qué observar |
|---|---|---|---|
| T10 | «Llega un **paciente nuevo** de Sanitas con orden de ecografía: déjalo **agendado**.» | Paciente + referente + CUPS + contrato + agenda en sala. | Tiempo total; tropiezos del stepper; ¿el autosave le da confianza? |
| T11 | «El paciente dice que su **teléfono cambió**; actualízalo desde la orden.» | Edita el existente y guarda (no crea duplicado). | |
| T12 | «Llega un caso de **accidente de tránsito (SOAT)**: crea la orden.» | El sistema lo lleva a tipo de usuario/cobertura válidos y exige SIRAS donde toca. | Si lo deja meterse por un camino inválido, es bug nuestro (matriz [[RF-01 · Cobertura y modalidad se definen en el Contrato|RVC005]]). |

## Rol: coordinador/a administrativo

| # | Tarea | Éxito | Qué observar |
|---|---|---|---|
| T13 | «Firmaron con una **prepagada nueva**: déjala lista para facturar radiología básica.» | Convenio + contrato con tarifa (typeahead CUPS), coberturas coherentes, copagos legales. | ¿Entiende por qué no puede habilitar sin tarifa? |
| T14 | «Ingresó un **radiólogo referente**: créale la cuenta y verifica que recepción ya pueda usarlo.» | Nueva cuenta (2 pasos) y el médico aparece en crear orden. | |

---

## Protocolo de la sesión

1. **Orden sugerido**: T10 → T7 → T1 → T4 (flujo feliz encadenado: la orden creada termina facturada), luego las de fricción (T5, T9, T12).
2. **Think-aloud**: pedir que verbalice; no ayudar antes de 60 s de bloqueo (anotar la ayuda).
3. **Métricas por tarea**: éxito sin ayuda / con ayuda / fallo · tiempo · nº de rodeos (pantallas equivocadas) · cita textual de la duda.
4. **Cierre por participante**: «¿Qué te dio miedo dañar?» + SUS corto (opcional).
5. **Reset**: recargar la página entre participantes.

## Hoja de registro (por participante)

```
Participante: ____  Rol real: ____  Fecha: ____
T#  | Éxito (solo/ayuda/fallo) | Tiempo | Rodeos | Cita / observación
T10 |                          |        |        |
T7  |                          |        |        |
T1  |                          |        |        |
T4  |                          |        |        |
T5  |                          |        |        |
T9  |                          |        |        |
T12 |                          |        |        |
...
Miedo a dañar: ______________________  SUS: ____
```

## Fuera de alcance hoy (no prometerlo en sesión)

- Soportes documentales dentro de la auditoría (hoy es revisión + confirmación).
- Deducciones (copago/cuota moderadora) en el modal de pre-factura — pendiente RECAUDO_TU.
- Radicación real ante la EPS (hoy es un paso simulado).

## Relacionado

- [[Ciclo de vida de la FEV — estados y operaciones asíncronas]]
- [[Errores del envío del RIPS — taxonomía y opciones de resolución (UX)]]
- [[_MOC Requisitos]] · [[_MOC Flujos]]
