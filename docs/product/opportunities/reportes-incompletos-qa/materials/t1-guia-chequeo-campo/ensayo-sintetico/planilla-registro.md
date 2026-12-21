---
source: synthetic
purpose: ensayo de T1, no es evidencia para decidir
template: ../planilla-registro.md
---

# Planilla de registro: T1 guia-chequeo-campo (ensayo sintético)

Una fila por agencia contactada. Detalle de cada conversación en
[notas-conversaciones.md](notas-conversaciones.md); mensajes y fechas en
[confirmaciones.md](confirmaciones.md).

| Campo | Lumen Auditorías | Mirada Sur | Vértice Research | Pulso Auto | Cuyo Consultores | Brújula Market | Biobío Research | Ruta Uno Consultora |
|---|---|---|---|---|---|---|---|---|
| Ciudad | Rosario | Córdoba Capital | CABA | Rosario | Mendoza | Córdoba Capital | Concepción (CL) | Salta |
| Fecha de la conversación | no se agendó (contacto 11/02) | 15/02/2027 | 16/02/2027 | 16/02/2027 | 17/02/2027 | 18/02/2027 | 19/02/2027 | 19/02/2027 |
| Quiénes estuvieron (rol) | - | dueño · coordinadora de campo | gerente de operaciones · coordinador de campo | dueño · coordinadora de campo | dueño · coordinadora de campo | gerente de operaciones · coordinador de campo | gerente de operaciones (socio, hace campo) | dueña · coordinador de campo |
| ¿Tiene chequeo de campo sistemático? | **sí → excluida del test** | no | no | no | no | no | no | no |
| ¿Se comprometió en la conversación? | - | sí | sí | sí | parcial | parcial | sí | no |
| Persona de campo | - | Marisol Quiroga | Facundo Arrieta | Tomás Bergero | Graciela Ponce | Rodrigo Maldonado | Héctor Valdebenito | - |
| Fecha de cierre de la próxima ola | - | 12/03/2027 | 19/03/2027 | 15/03/2027 | 18/03/2027 | 19/03/2027 | 17/03/2027 | - |
| ¿Acepta compartir el conteo de devoluciones? | - | sí | sí | sí | sí | sí | sí (dudó en la conversación) | - |
| Confirmación escrita recibida | - | sí · 16/02 | sí · 18/02 | sí · 22/02 | sí · 23/02 | sí · 24/02 | sí · 01/03 (fuera de plazo) | - |
| **Cuenta para el umbral** | - | **sí** | **sí** | **sí** | **sí** | **sí** | **no** (6 días hábiles) | **no** |
| Motivo si no se comprometió (textual) | - | - | - | - | "Todos los días no puedo. Lunes y jueves sí, que tengo la mañana." | "El mismo día no me da la jornada." | - | "No tenemos a nadie libre en campo durante la ola." |
| Motivo (categoría) | - | - | - | - | falta tiempo de campo | falta tiempo de campo | - | falta tiempo de campo |
| ¿Acepta solo la guía para shoppers? | - | también (aceptó las dos) | también | también | también | también | también | **sí** |
| Notas | contestó a la pregunta para agendar | completó los mínimos de audio en la conversación | duda sobre la foto de la orden de reparación cuando el taller no la entrega | quien hace el chequeo no estuvo en la conversación; sin mínimos de audio | compromiso con otra frecuencia que la de la guía | compromiso con otra frecuencia que la de la guía | confirmó tarde y aun así hizo el chequeo en la ola | manda la guía para shoppers al grupo |

## Lectura del resultado (completar al cierre)

- Agencias del segmento que conversaron (excluidas las que ya tienen chequeo): **7**
  → son 4 o más, el resultado no es `inconclusive`.
- Agencias que cuentan para el umbral: **5** (Mirada Sur, Vértice, Pulso Auto, Cuyo, Brújula)
- ¿Es al menos la mitad? **Sí, 5 de 7 (71%)** → `passed`
- Si es `failed`: no aplica.
  - motivo mayoritario entre las que no se comprometieron: (informativo) la única que no
    se comprometió, Ruta Uno, dice que a campo le falta tiempo. Las dos parciales dan el
    mismo motivo para la parte que no aceptan.
  - ¿la mayoría aceptó solo la guía para shoppers? no aplica (Ruta Uno sí).

**Decisión según la regla de T1:** continue → `concierge` en las agencias que se
comprometieron. Resultados en [resultado-concierge.md](resultado-concierge.md).

## Huecos de la planilla y de la regla que mostró el ensayo

Estos casos no los resuelve el diseño de T1 y conviene decidirlos antes de la corrida real:

1. **Compromiso parcial que cuenta.** Cuyo y Brújula cumplen el criterio del umbral
   (persona, fecha y conteo confirmados en plazo), pero se comprometieron a otra
   frecuencia que la de la guía. La planilla registra "parcial", pero el umbral no lo usa.
2. **Confirmación fuera de plazo con ejecución.** Biobío confirmó al sexto día hábil y
   aun así hizo el chequeo en toda la ola. Por la regla no cuenta.
3. **Quien hace el chequeo no estuvo en la conversación.** En Pulso Auto, el compromiso
   lo dio la coordinadora por otra persona. La planilla no lo distingue.
4. **Tiempo de campo.** La guía promete unas 2 horas por ola de 180 visitas, y el motivo
   de todos los que no aceptaron es el tiempo de campo, pero la planilla no registra
   cuánto tiempo llevó. Se pudo leer solo porque los chequeos de campo lo anotaron.
5. **Mínimos de audio en blanco.** Tres de las seis agencias que hicieron el chequeo
   no tenían mínimos de audio definidos (Pulso, Cuyo y Biobío). La planilla no lo registra.
