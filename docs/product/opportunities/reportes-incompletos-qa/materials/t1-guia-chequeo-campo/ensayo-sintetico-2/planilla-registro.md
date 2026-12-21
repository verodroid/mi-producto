---
source: synthetic
purpose: segundo ensayo de T1, no es evidencia para decidir
design: solution-tests.md, T1 revisado el 2026-12-21
---

# Planilla de registro: T1 guia-chequeo-campo (segundo ensayo sintético)

Una columna por agencia contactada. Campos según el diseño revisado de T1. Detalle en
[notas-conversaciones.md](notas-conversaciones.md).

| Campo | Puerto Shopper | Contraste | Trazo | Lupa Norte | Señal | Mosaico CX | Andén | Cuadrícula | Valle Insight |
|---|---|---|---|---|---|---|---|---|---|
| Ciudad | Mar del Plata | Córdoba Capital | Rosario | Tucumán | La Plata | Montevideo | Neuquén | Córdoba Capital | Santiago (CL) |
| Fecha de la conversación | no se agendó (contacto 07/01) | 11/01/2027 | 11/01/2027 | 12/01/2027 | 13/01/2027 | 13/01/2027 | 14/01/2027 | 14/01/2027 | 15/01/2027 |
| Quiénes estuvieron (rol) | - | dueño · coord. de campo | gerente de operaciones | dueña · coord. de campo | gerente de op. · coord. de campo | dueño · coord. de campo | gerente de op. · coord. de campo | dueño · coord. de campo | socia · coord. de campo |
| ¿Tiene chequeo de campo sistemático? | **sí → excluida** | no | no | no | no | no | no | no | no |
| ¿Se comprometió en la conversación? | - | sí | sí | parcial | parcial | sí | no | sí | no |
| Frecuencia de chequeo ofrecida | - | dentro de 24 h | dentro de 24 h | martes y viernes | en tanda los viernes | dentro de 24 h | - | dentro de 24 h | - |
| Persona de campo | - | Belén Acosta | Lucas Ferri | Diego Sosa | Florencia Gil | Natalia Silva | - | Sofía Vera | - |
| ¿Esa persona estuvo en la conversación? | - | sí | **no** (de licencia) | sí | sí | sí | - | sí | - |
| Fecha de cierre de la próxima ola | - | 12/02 | 05/02 | 09/02 | 12/02 | 10/02 | - | 11/02 | - |
| ¿Comparte el conteo de devoluciones? | - | sí | sí | sí | sí | sí | - | sí | - |
| Confirmación escrita (fecha · día hábil) | - | 12/01 · 1 | 14/01 · 3 (firma el gerente) | 13/01 · 1 | 15/01 · 2 | **22/01 · 7** | - | 18/01 · 2 | - |
| **Cuenta para el umbral** | - | **sí** | **sí** (por la regla) | **no** (parcial) | **no** (parcial) | **no** (fuera de plazo) | **no** | **sí** | **no** |
| Motivo si no cuenta (textual) | - | - | - | "Todos los días, imposible. Martes y viernes sí." | "Si lo reviso todos los días, no hago la asignación." | "Perdón la demora, estuvimos con un cierre." | "Si la plataforma me marcara lo que falta, lo hago." | - | "Las devoluciones no son nuestro problema." |
| Motivo (categoría) | - | - | - | falta tiempo de campo | falta tiempo de campo | (se comprometió; confirmó tarde) | falta herramienta | - | no lo ven como problema |
| ¿Acepta solo la guía para shoppers? | - | también | también | **sí** | **sí** | también | **sí** | también | **no** |
| Mínimos de audio definidos | - | 4 de 4 | 2 de 4 | 0 de 4 | 2 de 4 | 4 de 4 | 0 de 4 | 3 de 4 | 4 de 4 |
| Tiempo de campo que dice poder dar | - | 3 h por semana | "lo que haga falta" | 2 h por semana | 2 h por semana | sin dato | - | 1 h por día | - |

## Lectura del resultado

- Agencias del segmento que conversaron (sin la que tiene chequeo): **8** → son 4 o más.
- Agencias que cuentan para el umbral: **3** (Contraste, Trazo, Cuadrícula).
- ¿Es al menos la mitad? **No: 3 de 8 (37,5%)** → en el ensayo daría `failed`.
- Las que no cuentan son 5. Las que no se comprometieron (parciales y "no") son 4:
  Lupa Norte, Señal, Andén y Valle. Mosaico se comprometió, pero confirmó tarde.
  - ¿La mayoría acepta solo la guía para shoppers? Entre las 4: sí en 3 (Lupa, Señal,
    Andén). **Se cumple la condición de change.**
  - Motivos: falta tiempo de campo 2 (las dos parciales), falta herramienta 1 (Andén),
    no lo ven como problema 1 (Valle).

**Decisión según la regla de T1:** change. La versión reducida (solo la guía para
shoppers) necesita su propio test. El motivo mayoritario es el tiempo de campo; por la
regla de discard, eso reforzaría A1. Ver los huecos 3 y 4.

## Qué tan firme es el resultado

| Si… | Cuentan | Resultado |
|---|---|---|
| la regla actual | 3 de 8 | `failed` → change |
| Mosaico contara (confirmó tarde, pero en la conversación dijo que sí) | 4 de 8 | `passed` |
| Trazo no contara (la persona de campo no estuvo ni confirmó) | 2 de 8 | `failed` |
| Valle quedara fuera del segmento (no siente el problema) | 3 de 7 | `failed` |
| las parciales contaran, como en el diseño anterior | 5 de 8 | `passed` |

El resultado depende de dos decisiones de la regla: cuánto pesa la confirmación por
escrito en plazo y si cuenta un compromiso dado por otra persona. La exigencia de las
24 horas es la que más mueve: con el diseño anterior, este mismo grupo pasaba.

## Huecos de la regla que mostró este ensayo

1. **Compromiso por otra persona.** Trazo cuenta porque nombra una persona, aunque esa
   persona no estuvo ni confirmó. El diseño pide que esté en la conversación, pero no
   dice qué pasa si no está. Ya había pasado en el primer ensayo (Pulso Auto).
2. **"No se comprometen" en la regla de change.** No está claro si incluye a quien se
   comprometió en la conversación y confirmó tarde (Mosaico).
3. **Change y discard se superponen.** Con menos de la mitad, la regla de change se
   cumple si la mayoría acepta la guía para shoppers. La de discard usa el motivo. Acá
   se cumplen las dos condiciones. La regla no dice cuál va primero, ni si el motivo se
   usa igual para decidir entre A2 y A1.
4. **Una agencia que no siente el problema.** Valle devuelve "menos de uno de cada
   diez" reportes. Está en el segmento por no tener chequeo, pero el problema no la
   toca. Falta una pregunta de reclutamiento sobre la tasa de devolución.
5. **Tiempo de campo sin número.** Trazo dice "lo que haga falta" y Mosaico no lo dijo.
   Hay que pedirlo en horas por semana.
