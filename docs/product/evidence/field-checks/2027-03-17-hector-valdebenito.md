---
source: synthetic
type: chequeo-de-campo
purpose: ensayo de T1, no es evidencia para decidir
guide: docs/product/opportunities/reportes-incompletos-qa/materials/t1-guia-chequeo-campo/guia-chequeo-campo.md
test: T1 guia-chequeo-campo (concierge, primera ola con la guía)
controller: Héctor Valdebenito
role: gerente de operaciones y socio (hace el chequeo él mismo)
seniority: senior
years_in_role: 12
age: 51
agency: Biobío Research (mystery shopping automotriz y retail, 6 personas)
sector: automotriz, concesionarios
country: Chile
city: Concepción
program: marca japonesa, ola de marzo (salón y test drive)
wave_size: 58
check_period: 2027-03-01 a 2027-03-17 (lunes a viernes; las visitas del sábado se controlan el lunes)
audio_minimums: salón ___ · test drive ___ (la marca no los da; usó 15 y 20 "a ojo")
time_spent_field: 1 h 50 min en toda la ola
---

# Chequeo de campo: Biobío Research, ola de marzo

## Resumen de la ola

| Dato | Valor |
|---|---|
| Visitas de la ola | 58 (salón 30 · test drive 28) |
| Reportes controlados | 58 |
| Pasaron a QA a la primera | 49 |
| No pasaron a QA (con faltante) | 9 |
| Completados después del pedido | 5 |
| Anulados y reprogramados (revisita pagada) | 3 |
| Pasó a QA con autorización del gerente | 1 |
| Pedidos enviados a shoppers | 14 |
| Tiempo de campo total | 1 h 50 min |
| Revisitas pagadas por la agencia | 3 (unos USD 45 cada una) |
| Devueltos por QA por datos faltantes, ola anterior (febrero) | 9 de 55 (16,4%) |
| Devueltos por QA por datos faltantes, esta ola | 5 de 58 (8,6%) |

## Planilla del día: lunes 8 de marzo (visitas del viernes 5 y sábado 6)

| Código | Tipo | Hay audio | Audio ≥ mínimo | No se corta | Fotos completas | Foto con fecha y hora | Fecha foto = visita | Fecha y hora posibles | Estado |
|---|---|---|---|---|---|---|---|---|---|
| BB-0305-A | S | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| BB-0305-B | TD | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| BB-0306-A | TD | [x] | [ ] | [ ] | [x] | [x] | [x] | [x] | **No pasa a QA** |
| BB-0306-B | S | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| BB-0306-C | TD | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| BB-0306-D | TD | [x] | [x] | [ ] | [x] | [x] | [x] | [x] | **No pasa a QA** |

Tiempo del día: 15 min para 6 reportes.

## Notas enviadas al shopper

> **Para:** Felipe (SH-BB05) · **Visita:** BB-0306-A · **Fecha:** lunes 8, 10:10 · **Canal:** WhatsApp
>
> Felipe, el audio del test drive del sábado (BB-0306-A) dura 12 minutos y se corta en el auto. Necesito el resto hoy. Si no lo tienes, dime.

> **Para:** Felipe (SH-BB05) · **Visita:** BB-0306-A · **Fecha:** lunes 8, 13:45 · **Canal:** WhatsApp
>
> Ok. Si te entró una llamada y se cortó, no hay nada que recuperar. Hay que volver a hacer la visita. Te paso fecha.

> **Para:** Constanza (SH-BB11) · **Visita:** BB-0306-D · **Fecha:** lunes 8, 10:14 · **Canal:** WhatsApp
>
> Constanza, en BB-0306-D el audio se termina antes de que te den la cotización. ¿Grabaste algo después? Súbelo hoy.

## Registro de faltantes (toda la ola)

| Código de visita | Tipo | Qué faltaba | Veces pedido | Resolución | Días hasta completar |
|---|---|---|---|---|---|
| BB-0302-B | S | fotos sin fecha ni hora | 1 | completado mismo día | 0 |
| BB-0304-A | TD | audio se corta en el auto (entró una llamada) | 2 | anulado y reprogramado | - |
| BB-0306-A | TD | audio se corta en el auto (entró una llamada) | 2 | anulado y reprogramado | - |
| BB-0306-D | TD | audio se corta antes de la cotización | 1 | completado mismo día (tenía una segunda grabación) | 0 |
| BB-0309-C | S | falta foto del frente | 1 | completado mismo día | 0 |
| BB-0311-A | TD | audio de 14 min, mínimo usado 20 | 2 | pasó a QA con autorización (la visita fue corta, el vendedor no hizo la prueba completa) | - |
| BB-0313-B | TD | audio se corta en el auto (entró una llamada) | 2 | anulado y reprogramado | - |
| BB-0315-A | S | fotos sin fecha ni hora | 1 | completado día siguiente | 1 |
| BB-0316-B | S | fecha y hora de la visita fuera del horario | 2 | completado mismo día (horario de verano del concesionario) | 0 |

## Comentario de campo

Bajaron las devoluciones, sí. Pero tres revisitas me costaron más de lo que ahorró QA esta ola. Lo de la llamada que corta la grabación pasa siempre en el test drive, y eso no lo arregla un chequeo: hay que decirle al shopper que ponga el teléfono en avión antes de entrar. El mínimo de audio lo inventé yo, la marca no lo dice.
