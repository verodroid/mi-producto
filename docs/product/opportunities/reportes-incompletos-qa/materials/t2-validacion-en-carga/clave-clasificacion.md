# Clave de clasificación: T2 validacion-en-carga

*Revisada el 2026-12-21 después del ensayo sintético
([ensayo-sintetico/resultado.md](ensayo-sintetico/resultado.md)).*

Cada persona clasifica todas las filas por su cuenta, sin ver la clasificación de
la otra. Se clasifica con lo que dice el motivo y los campos de la fila. El reporte
o el formulario solo se abren en los casos que esta clave indica.

**Duración mínima de audio:** la de cada agencia y tipo de visita, en la columna
`min_audio_configurado`. No hay un mínimo único del segmento. Si la columna está
vacía, la agencia no definió un mínimo para ese tipo de visita (ver el paso 1).

## Antes de clasificar: marcar los motivos ambiguos

La PM completa la columna `ambiguo` (sí o no) **antes** de que empiece la
clasificación, solo con el texto del motivo. Es "sí" si el motivo es uno de estos:
- "Audio cortado" o parecido, sin duración en `duracion_audio_min`;
- "Falta la foto de X" (una foto puntual, no una cantidad);
- más de un motivo en la misma devolución;
- fecha de la foto distinta en una visita que cruza la medianoche o que no tiene
  horario declarado.

Para estas filas, el paso 1 dice qué mirar. El acuerdo se mide aparte en ellas
(ver la lectura del resultado).

## Paso 1: categoría (una por fila)

**D. Falta un dato y era detectable al enviar.** La app podría haberlo visto sin
interpretar contenido:
- no hay audio, o el audio no se puede reproducir hasta el final;
- el audio dura menos que el mínimo de **esa agencia** para ese tipo de visita.
  Si la agencia no tiene mínimo, un audio corto **no** es D: la app no tendría
  contra qué compararlo;
- una foto no tiene fecha ni hora en sus datos;
- la fecha de una foto está fuera del día de la visita. Si la visita cruza la
  medianoche, cuenta el horario declarado de la visita, no el día calendario;
- faltan fotos obligatorias: menos fotos que las pedidas, o un espacio de foto
  obligatoria vacío.

**N. Falta o falla un dato, pero no era detectable al enviar.** Hace falta mirar o
escuchar el contenido:
- la foto está pero es incorrecta, de otro lugar o ilegible;
- el audio dura lo esperado (o la agencia no tiene mínimo) pero se corta o no se
  oye en un tramo clave;
- falta una foto específica que no tiene un espacio propio en el formulario.

**X. No es por datos faltantes.** Narrativa que no coincide con el puntaje, criterio
de la marca, error de puntaje, visita dudosa por el contenido, u otro.

**S. Sin información.** El motivo está vacío o no dice qué faltaba, y el reporte
tampoco lo aclara. Se excluye del cálculo.

Ejemplos ilustrativos (no son casos reales):
| Motivo | Categoría | Por qué |
|---|---|---|
| "Audio de 2 min, la visita fue de test drive" (mínimo de la agencia: 30) | D | dura menos que el mínimo |
| "Audio de 12 min, la visita fue de taller" (la agencia no tiene mínimo) | N | sin mínimo, la app no lo detecta |
| "Fotos del salón sin fecha" | D | sin metadatos |
| "Se corta el audio justo cuando le explican el presupuesto" | N | la duración está bien; el problema está en el contenido |
| "La foto de la orden de reparación es del mostrador" | N | la foto existe; el contenido es incorrecto |
| "En la narrativa dice que le ofrecieron café y puso que no" | X | no falta ningún dato |
| "Devuelto" | S | no dice qué faltaba |

**Cómo se resuelven los ambiguos** (cada clasificadora por su cuenta):
- **"Audio cortado" sin duración:** abrir el reporte y mirar la duración del audio.
  Si es menor que el mínimo de la agencia, o no se reproduce hasta el final, es D.
  Si dura lo esperado y se corta en un tramo, es N. Si la agencia no tiene mínimo y
  el audio se reproduce entero, es N.
- **"Falta la foto de X":** abrir el formulario del cuestionario de esa agencia. Si X
  tiene un espacio de foto obligatoria propio, es D. Si las fotos se suben todas
  juntas sin espacios, es N.
- **Más de un motivo:** si alguno es D, va D.
- **Visita que cruza la medianoche:** comparar la hora de la foto con el horario
  declarado de la visita. Si la visita no tiene horario declarado, comparar solo la
  fecha y anotarlo en `notas`.

## Paso 2: cómo terminó (solo filas D)

Sale del campo "qué pasó después":
- **Tenía el original:** reenviado y aprobado, **o reenviado y devuelto de nuevo
  por otro motivo**. En los dos casos, la pieza que faltaba volvió. La segunda
  devolución es por otra cosa y es otra fila.
- **No lo tenía:** anulado, o reenviado y devuelto de nuevo por el mismo motivo.
- **Sin dato:** sin cambios o campo vacío. Se excluye del cálculo de (b).

Esta regla se fijó el 2026-12-21, antes de ver los datos reales. La lectura del
resultado igual informa cuántas filas son "devuelto de nuevo por otro motivo".

## Unidad

La unidad es **la devolución**, como dice la creencia #13. Si un reporte se devolvió
más de una vez, cada devolución es una fila y se clasifica por separado. La lectura
del resultado informa también el cálculo por reporte, como dato que no decide.
