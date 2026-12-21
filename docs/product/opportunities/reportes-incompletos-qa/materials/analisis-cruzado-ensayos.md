---
source: synthetic
purpose: leer juntos los ensayos sintéticos de T1 y T2 antes de las corridas reales
created: 2026-12-21
inputs:
  - materials/t1-guia-chequeo-campo/ensayo-sintetico/ (primer ensayo de T1, diseño anterior)
  - materials/t1-guia-chequeo-campo/ensayo-sintetico-2/ (segundo ensayo de T1, diseño revisado)
  - materials/t2-validacion-en-carga/ensayo-sintetico/ (ensayo de T2)
---

# Análisis cruzado de los ensayos sintéticos: T1 y T2

**Todo lo que se cruza acá es inventado.** Sirve para preparar la lectura conjunta de
las corridas reales, no para decidir. Ningún número de este archivo verifica ni refuta
la #12 o la #13.

## Qué dio cada ensayo

| Ensayo | Señal | Valor | En el ensayo | Qué lo da vuelta |
|---|---|---|---|---|
| T1, primer ensayo (diseño anterior) | agencias comprometidas | 5 de 7 (71%) | `passed` | — |
| T1, segundo ensayo (diseño revisado) | agencias comprometidas, con chequeo dentro de 24 h | 3 de 8 (37,5%) | `failed` → change | una confirmación tarde que cuente (4 de 8) |
| T2 | (a) detectables al enviar | 67,1% | cumple | cómo se resuelven los motivos ambiguos (61% a 70%) |
| T2 | (b) el shopper tenía el original | 52,3% | cumple por 3 filas | "devuelto de nuevo por otro motivo" (48,3%) |

Los tres resultados quedan cerca del umbral y dependen de una regla que no estaba
escrita. La lección compartida: **fijar las reglas antes de ver los datos reales**. En
T2 ya están fijadas (2026-12-21). En T1 quedan los huecos del segundo ensayo.

## Lo que muestran juntos

### 1. Cada alternativa cubre una parte distinta de lo que falta

En el ensayo de T2, el shopper todavía tenía el original en el 75% de las fotos que
faltaban por cantidad y en el 54% de los audios, pero solo en el 37% de las fotos sin
fecha y en el 25% de las fotos con otra fecha. Las fotos sin fecha son las que pasaron
por WhatsApp: cuando QA las pide, el shopper vuelve a mandar la copia sin datos o ya
borró el original.

Eso es justo lo que la **guía para shoppers** de A3 intenta prevenir ("mandar las fotos
como documento, no como foto"). En el segundo ensayo de T1 fue la parte más aceptada:
la aceptaron 7 de 8 agencias. Solo la rechazó Valle, que no siente el problema.

**Hipótesis para las corridas reales, no conclusión:** bloquear al enviar (A1) rinde en
el audio y en la cantidad de fotos, y la guía para shoppers rinde en las fotos sin
fecha. Si las corridas reales muestran el mismo patrón, la versión a probar es A1 más
la guía para shoppers. Y la versión reducida que deja la regla de change de T1 (solo la
guía para shoppers) tiene un objetivo concreto: bajar las fotos sin fecha.

### 2. El control de audio de A1 depende de mínimos que muchas agencias no tienen

La spec dice que, si la agencia no definió un mínimo para un tipo de visita, la app
solo controla que haya audio y que se reproduzca entero. En los ensayos:
- En el segundo ensayo de T1, solo 3 de 8 agencias tienen los 4 mínimos. A 5 les falta
  el de competencia y a 4, el de taller. 2 no tienen ninguno.
- En el primero, 3 de las 6 agencias que hicieron el chequeo no tenían mínimos.
- En T2, una de las 5 agencias (AG-04, el 18% de la muestra) no tiene mínimos.

Si la corrida real se parece, una parte grande de los audios cortos no se puede
detectar al enviar, por falta de configuración y no por falta de tecnología. Eso baja
(a) en las agencias sin mínimos y achica la cobertura de la primera historia de la spec.

**Qué conviene hacer:**
- En la lectura de T2, informar (a) por separado para agencias con y sin mínimos (dato
  informativo).
- En la spec, registrar el supuesto: las agencias configuran los mínimos de audio
  cuando la funcionalidad los pide. Hoy no está en el registro.

### 3. El motivo por el que una agencia no adopta el chequeo dice qué software probar

La regla de T1 usa el motivo para elegir el camino. En el segundo ensayo, falta tiempo
de campo en 2 casos, con eso se refuerza A1, que no usa tiempo de campo. Falta una
herramienta en 1 caso (Andén: "Si la plataforma me marcara lo que falta, lo hago"),
con eso se reabriría A2. Y en 1 caso no lo ven como problema. Lo de Andén también
apoya A1: lo que pide es que alguien marque lo que falta, no que se lo pongan a campo.

### 4. Lectura conjunta propuesta para las corridas reales

Para acordar antes de correrlas, no es una decisión:

| T1 real | T2 real | Lectura |
|---|---|---|
| `passed` | `passed` | Las dos funcionan. T3 dice si la guía alcanza; si alcanza, A1 compite contra algo gratis y su valor es no usar tiempo de campo |
| `failed` por tiempo de campo | `passed` | Camino más claro para A1: el problema es real, el proceso manual no se sostiene y lo que falta se detecta al enviar |
| `failed` por falta de herramienta | `passed` | A1 y A2 compiten. A1 ataca el origen y A2 sostiene el proceso; decide el costo de construir cada una |
| cualquiera | (a) cumple, (b) no | Versión de A1 que avisa al grabar o al sacar la foto, más la guía para shoppers en las fotos |
| cualquiera | (a) no cumple | A1 cae y se reabre A4 (`ciclo-devolucion`) |

## Qué falta antes de las corridas reales

- **T1:** resolver los 5 huecos del segundo ensayo
  ([planilla](t1-guia-chequeo-campo/ensayo-sintetico-2/planilla-registro.md)) y rearmar
  los materiales con `/build-solution-test`.
- **T2:** la extracción de tech. Las correcciones del ensayo ya están aplicadas.
- **Spec:** proponer al registro el supuesto sobre los mínimos de audio (punto 2).
