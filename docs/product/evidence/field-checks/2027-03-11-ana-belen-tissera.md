---
source: synthetic
type: chequeo-de-campo
purpose: ensayo de T1, no es evidencia para decidir
guide: docs/product/opportunities/reportes-incompletos-qa/materials/t1-guia-chequeo-campo/guia-chequeo-campo.md
test: T1 guia-chequeo-campo (concierge, primera ola con la guía)
controller: Ana Belén Tissera
role: controladora de campo (fue shopper 7 años en la misma agencia)
seniority: junior en el rol, experta en la visita
years_in_role: 1
age: 31
agency: Tándem Investigación (mystery shopping automotriz, 12 personas)
sector: automotriz, concesionarios
country: Argentina
city: Córdoba Capital
program: marca sueca, ola de marzo (salón y test drive)
wave_size: 64
check_period: 2027-03-01 a 2027-03-11
audio_minimums: salón 20 min · test drive 35 min
time_spent_field: 1 h 40 min en toda la ola
---

# Chequeo de campo: Tándem Investigación, ola de marzo

## Resumen de la ola

| Dato | Valor |
|---|---|
| Visitas de la ola | 64 (salón 22 · test drive 42) |
| Reportes controlados | 64 |
| Pasaron a QA a la primera | 53 |
| No pasaron a QA (con faltante) | 11 |
| Completados el mismo día | 9 |
| Escalados a QA por fecha sospechosa | 2 |
| Pedidos enviados a shoppers | 13 |
| Tiempo de campo total | 1 h 40 min |
| Devueltos por QA por datos faltantes, ola anterior (febrero) | 14 de 60 (23,3%) |
| Devueltos por QA por datos faltantes, esta ola | 3 de 64 (4,7%) |

## Planilla del día: jueves 4 de marzo

| Código | Tipo | Hay audio | Audio ≥ mínimo | No se corta | Fotos completas | Foto con fecha y hora | Fecha foto = visita | Fecha y hora posibles | Estado |
|---|---|---|---|---|---|---|---|---|---|
| TI-SE-15 | TD | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| TI-SE-16 | TD | [x] | [x] | [x] | [x] | [x] | [ ] | [x] | **No pasa a QA** |
| TI-SE-17 | S | [x] | [x] | [x] | [x] | [ ] | [ ] | [x] | **No pasa a QA** |
| TI-SE-18 | TD | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| TI-SE-19 | TD | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| TI-SE-20 | TD | [x] | [x] | [ ] | [x] | [x] | [x] | [x] | **No pasa a QA** |
| TI-SE-21 | S | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |

Tiempo del día: 14 min para 7 reportes.

## Notas enviadas al shopper (mismo día)

> **Para:** Nahuel (SH-T30) · **Visita:** TI-SE-16 · **Hora:** 18:20 · **Canal:** WhatsApp
>
> Hola Nahuel, en el test drive de hoy (TI-SE-16) tres fotos dicen 19 de febrero y la visita es del 4 de marzo. ¿Son de esta visita? Mándame las de hoy, por favor. Si no las tienes, avísame.

> **Para:** Flor (SH-T08) · **Visita:** TI-SE-17 · **Hora:** 18:24 · **Canal:** WhatsApp
>
> Hola Flor, las fotos del salón (TI-SE-17) llegaron sin fecha. Te mando un audio de 30 segundos con cómo pasarlas como documento desde WhatsApp, así no pierden los datos. Súbelas hoy y queda listo.

> **Para:** Pablo (SH-T19) · **Visita:** TI-SE-20 · **Hora:** 18:31 · **Canal:** WhatsApp
>
> Hola Pablo, el audio del test drive (TI-SE-20) se corta cuando están volviendo al salón, antes de la oferta. ¿Tienes la segunda parte? Súbela hoy, porfa.

## Registro de faltantes (toda la ola)

| Código de visita | Tipo | Qué faltaba | Veces pedido | Resolución | Días hasta completar |
|---|---|---|---|---|---|
| TI-SE-03 | TD | audio de 28 min, mínimo 35 | 1 | completado mismo día | 0 |
| TI-SE-07 | S | fotos sin fecha ni hora | 1 | completado mismo día | 0 |
| TI-SE-11 | TD | audio se corta antes de la oferta | 1 | completado mismo día | 0 |
| TI-SE-16 | TD | fecha de foto distinta de la visita (fotos de febrero) | 2 | escalado a QA por sospecha (fotos de otra ola) | - |
| TI-SE-17 | S | fotos sin fecha ni hora | 1 | completado mismo día | 0 |
| TI-SE-20 | TD | audio se corta antes de la oferta | 1 | completado mismo día | 0 |
| TI-SE-29 | TD | fotos sin fecha ni hora | 1 | completado mismo día | 0 |
| TI-SE-34 | TD | falta foto del auto de prueba con patente | 1 | completado mismo día | 0 |
| TI-SE-41 | S | fotos sin fecha ni hora | 1 | completado mismo día | 0 |
| TI-SE-48 | TD | fecha de foto distinta de la visita (fotos de enero) | 2 | escalado a QA por sospecha (fotos de otra ola) | - |
| TI-SE-55 | TD | audio de 31 min, mínimo 35 | 1 | completado mismo día | 0 |

## Comentario de campo

Lo de la fecha de las fotos es lo que más sirve: las dos de febrero y enero eran fotos reutilizadas de otra ola, eso lo vi hacer cuando era shopper y no lo pescaba nadie. Con el audio de cómo mandar como documento, solo dos volvieron a mandar fotos sin fecha, y eran shoppers nuevos que no lo habían recibido.
