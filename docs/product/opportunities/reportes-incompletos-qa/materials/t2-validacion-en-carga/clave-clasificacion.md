# Clave de clasificación: T2 validacion-en-carga

Cada persona clasifica todas las filas por su cuenta, sin ver la clasificación de
la otra. Se clasifica con lo que dice el motivo y los campos de la fila. No se
abre el reporte salvo que el motivo esté vacío o diga solo "devuelto".

**Duración mínima de audio por tipo de visita** (completar antes de clasificar):
salón: ___ min · test drive: ___ min · taller: ___ min · competencia: ___ min.

## Paso 1: categoría (una por fila)

**D. Falta un dato y era detectable al enviar.** La app podría haberlo visto sin
interpretar contenido:
- no hay audio, o el audio dura menos que el mínimo del tipo de visita;
- una foto no tiene fecha ni hora en sus datos;
- la fecha de una foto es distinta de la fecha de la visita;
- faltan fotos obligatorias: menos fotos que las pedidas, o un espacio de foto
  obligatoria vacío.

**N. Falta o falla un dato, pero no era detectable al enviar.** Hace falta mirar o
escuchar el contenido:
- la foto está pero es incorrecta, de otro lugar o ilegible;
- el audio tiene la duración esperada pero se corta o no se oye en un tramo clave;
- falta una foto específica que no tiene un espacio propio en el formulario.

**X. No es por datos faltantes.** Narrativa que no coincide con el puntaje, criterio
de la marca, error de puntaje, visita dudosa por el contenido, u otro.

**S. Sin información.** El motivo está vacío o no dice qué faltaba, y el reporte
tampoco lo aclara. Se excluye del cálculo.

Ejemplos ilustrativos (no son casos reales):
| Motivo | Categoría | Por qué |
|---|---|---|
| "Audio de 2 min, la visita fue de test drive" | D | dura menos que el mínimo |
| "Fotos del salón sin fecha" | D | sin metadatos |
| "Se corta el audio justo cuando le explican el presupuesto" | N | la duración está bien; el problema está en el contenido |
| "La foto de la orden de reparación es del mostrador" | N | la foto existe; el contenido es incorrecto |
| "En la narrativa dice que le ofrecieron café y puso que no" | X | no falta ningún dato |
| "Devuelto" | S | no dice qué faltaba |

**Casos límite**
- Más de un motivo en una devolución: si alguno es D, va D.
- "Falta la foto de X": D si el formulario tiene un espacio obligatorio para X;
  N si las fotos se suben todas juntas sin espacios.

## Paso 2: cómo terminó (solo filas D)

Sale del campo "qué pasó después":
- **Tenía el original:** reenviado y aprobado, sin volver a ser devuelto por el
  mismo motivo.
- **No lo tenía:** anulado, o reenviado y devuelto de nuevo por el mismo motivo.
- **Sin dato:** sin cambios o campo vacío. Se excluye del cálculo de (b).
