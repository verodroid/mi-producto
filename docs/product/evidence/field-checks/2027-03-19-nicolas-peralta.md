---
source: synthetic
type: chequeo-de-campo
purpose: ensayo de T1, no es evidencia para decidir
guide: docs/product/opportunities/reportes-incompletos-qa/materials/t1-guia-chequeo-campo/guia-chequeo-campo.md
test: T1 guia-chequeo-campo (concierge, primera ola con la guía)
controller: Nicolás Peralta
role: coordinador de campo
seniority: semi senior
years_in_role: 3
age: 36
agency: Norte Mystery (mystery shopping automotriz y agro, 8 personas)
sector: concesionarios de maquinaria agrícola y camionetas
country: Argentina
city: San Miguel de Tucumán
program: marca de maquinaria agrícola (tractores, cosechadoras y camionetas de trabajo), ola de marzo (salón y demostración en campo)
wave_size: 54
check_period: 2027-03-01 a 2027-03-19
audio_minimums: salón 15 min · demostración en campo 30 min (agregado a mano; la guía no tiene ese tipo de visita)
time_spent_field: 1 h 15 min en toda la ola
---

# Chequeo de campo: Norte Mystery, ola de marzo

## Resumen de la ola

| Dato | Valor |
|---|---|
| Visitas de la ola | 54 (salón 36 · demostración en campo 18) |
| Reportes controlados | 54 |
| Pasaron a QA a la primera | 44 |
| No pasaron a QA (con faltante) | 10 |
| Completados el mismo día | 6 |
| Completados al día siguiente o después (sin señal en zona rural) | 3 |
| Pasaron sin cambios después de consultar (falso faltante) | 1 |
| Anulados | 0 |
| Pedidos enviados a shoppers | 12 |
| Tiempo de campo total | 1 h 15 min |
| Devueltos por QA por datos faltantes, ola anterior (febrero) | 6 de 50 (12,0%) |
| Devueltos por QA por datos faltantes, esta ola | 4 de 54 (7,4%) |

## Planilla del día: viernes 12 de marzo

| Código | Tipo | Hay audio | Audio ≥ mínimo | No se corta | Fotos completas | Foto con fecha y hora | Fecha foto = visita | Fecha y hora posibles | Estado |
|---|---|---|---|---|---|---|---|---|---|
| NM-AG-26 | S | [x] | [x] | [x] | [x] | [x] | [x] | [ ] | **No pasa a QA** |
| NM-AG-27 | DC | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| NM-AG-28 | S | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |
| NM-AG-29 | S | [x] | [x] | [x] | [x] | [x] | [x] | [ ] | **No pasa a QA** |
| NM-AG-30 | DC | [x] | [x] | [x] | [x] | [x] | [x] | [x] | Pasa a QA |

Tiempo del día: 11 min para 5 reportes. Tipo DC: demostración en campo.

## Notas enviadas al shopper (mismo día)

> **Para:** Ramón (SH-TU03) · **Visita:** NM-AG-26 · **Hora:** 19:30 · **Canal:** WhatsApp
>
> Hola Ramón, en NM-AG-26 la visita está cargada a las 21:40 y el concesionario cierra a las 19. ¿Es la hora en que cargaste el reporte? Corrígela con la hora real de la visita y queda listo.

> **Para:** Ramón (SH-TU03) · **Visita:** NM-AG-26 · **Hora:** 19:52 · **Canal:** WhatsApp
>
> Perfecto, gracias. La próxima pon la hora en que entraste al concesionario, no la de carga.

> **Para:** Mariela (SH-TU09) · **Visita:** NM-AG-29 · **Hora:** 19:36 · **Canal:** WhatsApp
>
> Hola Mariela, la visita NM-AG-29 está cargada un sábado a las 15 y en la plataforma figura que el concesionario de Famaillá cierra los sábados a las 13. ¿Fue ese día?

## Registro de faltantes (toda la ola)

| Código de visita | Tipo | Qué faltaba | Veces pedido | Resolución | Días hasta completar |
|---|---|---|---|---|---|
| NM-AG-04 | S | hora de la visita fuera del horario (cargó la hora de carga) | 1 | completado mismo día | 0 |
| NM-AG-07 | DC | audio de 22 min, mínimo 30 | 1 | completado al día siguiente (sin señal en el campo) | 1 |
| NM-AG-11 | S | hora de la visita fuera del horario (cargó la hora de carga) | 1 | completado mismo día | 0 |
| NM-AG-15 | DC | faltan fotos de la máquina en demostración | 2 | completado a los 2 días (sin señal en el campo) | 2 |
| NM-AG-18 | S | hora de la visita fuera del horario (cargó la hora de carga) | 1 | completado mismo día | 0 |
| NM-AG-22 | S | fecha de la visita en domingo (concesionario cerrado) | 1 | completado mismo día (era el sábado) | 0 |
| NM-AG-26 | S | hora de la visita fuera del horario (cargó la hora de carga) | 1 | completado mismo día | 0 |
| NM-AG-29 | S | hora de la visita fuera del horario del sábado | 2 | pasó sin cambios: el horario de la plataforma estaba desactualizado, el concesionario ahora abre hasta las 17 | 0 |
| NM-AG-38 | DC | fotos sin fecha ni hora | 1 | completado al día siguiente (sin señal en el campo) | 1 |
| NM-AG-45 | S | hora de la visita fuera del horario (cargó la hora de carga) | 1 | completado mismo día | 0 |

## Comentario de campo

Acá casi no falta audio ni fotos; lo que falla es la hora, porque la app propone la hora de carga y el shopper no la cambia. Se arregla con un mensaje. En las demostraciones en campo no hay señal, así que "el mismo día" no siempre se puede. Y el horario de los concesionarios en la plataforma hay que revisarlo, uno estaba viejo.
