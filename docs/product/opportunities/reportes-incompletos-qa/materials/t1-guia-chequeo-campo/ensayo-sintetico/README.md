---
source: synthetic
purpose: ensayo de T1 (guia-chequeo-campo) de punta a punta, antes de correrlo con agencias reales
created: 2026-12-21
---

# Ensayo sintético de T1: guia-chequeo-campo

**Todo lo que está en esta carpeta es inventado.** Sirve para practicar el análisis,
probar la planilla y la regla de decisión, y encontrar huecos antes de la corrida
real. No es evidencia: no se usa para pasar T1 a `passed` o `failed`, ni para
cambiar la creencia #12.

## Qué hay

| Archivo | Qué es | Paso de T1 |
|---|---|---|
| [planilla-registro.md](planilla-registro.md) | La planilla de registro completa, una ficha por agencia contactada, con la lectura del resultado | conversaciones y confirmación |
| [notas-conversaciones.md](notas-conversaciones.md) | Notas de quien condujo cada conversación, con frases textuales | conversaciones |
| [confirmaciones.md](confirmaciones.md) | Mensajes de confirmación enviados y respuestas, con fecha | confirmación por escrito |
| [resultado-concierge.md](resultado-concierge.md) | Devoluciones por datos faltantes de la ola anterior y de la ola con la guía, por agencia | siguiente paso: concierge |

Los chequeos de campo de la ola con la guía están en
[evidence/field-checks/](../../../../../evidence/field-checks/), también marcados
`source: synthetic`. Seis de esos doce son de agencias de esta muestra:

| Agencia | Chequeo de campo |
|---|---|
| Mirada Sur | [2027-03-12-marisol-quiroga.md](../../../../../evidence/field-checks/2027-03-12-marisol-quiroga.md) |
| Vértice Research | [2027-03-19-facundo-arrieta.md](../../../../../evidence/field-checks/2027-03-19-facundo-arrieta.md) |
| Pulso Auto | [2027-03-15-tomas-bergero.md](../../../../../evidence/field-checks/2027-03-15-tomas-bergero.md) |
| Cuyo Consultores | [2027-03-18-graciela-ponce.md](../../../../../evidence/field-checks/2027-03-18-graciela-ponce.md) |
| Brújula Market | [2027-03-19-rodrigo-maldonado.md](../../../../../evidence/field-checks/2027-03-19-rodrigo-maldonado.md) |
| Biobío Research | [2027-03-17-hector-valdebenito.md](../../../../../evidence/field-checks/2027-03-17-hector-valdebenito.md) |

Los otros seis (Faro, Andes Shopper Lab, Tándem, Ojo Cliente, Norte Mystery y
Prisma CX) no entran en la muestra de T1. Sirven como contexto o para ensayar la
clasificación de T2 con `registro-faltantes.csv`.

## Calendario del ensayo

- Conversaciones: del lunes 15 al viernes 19 de febrero de 2027.
- Confirmaciones por escrito: hasta 5 días hábiles después de cada conversación.
- Ola con la guía (concierge): marzo de 2027, con cierres entre el 12 y el 19 de marzo.
