---
source: synthetic
purpose: ensayo de T2, no es evidencia para decidir
belief: "#13 [feature: validacion-en-carga] [value]"
created: 2026-12-21
---

# Resultado del ensayo sintético de T2

Cuentas según [lectura-resultado.md](../lectura-resultado.md) sobre
[planilla-clasificacion.csv](planilla-clasificacion.csv).

## Cuentas

| Paso | Valor | Regla | En el ensayo |
|---|---|---|---|
| Extracción | 412 devoluciones, 5 agencias | ≥ 4 agencias | cumple |
| Muestra | 300 al azar (AG-01 86 · AG-02 69 · AG-03 63 · AG-04 54 · AG-05 28) | hasta 300 | cumple |
| Acuerdo entre clasificadoras | 82,7% (248 de 300) | ≥ 80% | cumple, sin segunda ronda |
| Categorías finales | D 163 · N 80 · X 40 · S 17 | — | — |
| Base de (a) | 243 (D + N) | ≥ 150 | cumple |
| **(a)** detectables al enviar | **67,1%** (163 / 243) | ≥ 60% | cumple |
| Dato informativo: D / (total sin S) | 57,6% (163 / 283) | no decide | — |
| Base de (b) | 149 filas D con "sí" o "no" (14 sin dato) | — | — |
| **(b)** el shopper tenía el original | **52,3%** (78 / 149) | > 50% | cumple por 3 filas |

**En el ensayo daría `passed`**, y la decisión sería continue: test de usabilidad con 5 shoppers. Pero el resultado es frágil, y eso es lo que más enseña el ensayo.

## Lo que muestra el ensayo

1. **El 80% de acuerdo no cuida la parte que decide.** En el total, el acuerdo es del 82,7%. Pero en los 67 motivos ambiguos baja al 43%, contra el 94% en los claros. Si los ambiguos se hubieran resuelto como los leyó cada clasificadora, (a) daría 69,6% con una y 61,0% con la otra. Es decir, la clasificadora decide si se pasa raspando o con margen. Los desacuerdos se acordaron revisando juntas, y la clave no dice cómo.
2. **"Devuelto de nuevo por otro motivo" no está en la clave.** Son 6 filas D. Se tomaron como "tenía el original", porque la pieza que faltaba volvió. Si se toman como "no lo tenía", (b) da 48,3% (72 / 149) y **T2 pasa a `failed` → change**. Si se toman como "sin dato", da 50,3% (72 / 143) y pasa por una décima. Un hueco de la clave da vuelta el resultado.
3. **La clave usa mínimos de audio del segmento, y la spec usa los de cada agencia.** AG-04 no tiene mínimos configurados (54 filas de la muestra). Con la clave actual, su "audio de 12 min" se juzga contra un mínimo que la agencia nunca pidió. La spec dice que, sin mínimo, solo se controla que haya audio y que no esté cortado.
4. **Un mismo reporte aparece varias veces.** Hay 23 devoluciones repetidas del mismo reporte, como el shopper de Daniela que mandó la misma foto tres veces. En el ensayo no mueve (a) (67,0% contando por reporte), pero la lectura no dice si la unidad es la devolución o el reporte.
5. **El promedio de (b) esconde dos realidades.** El shopper tenía el original en el 75% de las fotos faltantes por cantidad y en el 54% de los audios, pero solo en el 37% de las fotos sin fecha y en el 25% de las fotos con otra fecha. Si la corrida real se parece a esto, el bloqueo al enviar sirve para el audio y para la cantidad de fotos, y para las fotos sin fecha hace falta avisar al sacar la foto: la versión de la regla change.
6. **La planilla no tenía las columnas para clasificar.** El pedido de extracción trae la opción del motivo, la duración del audio, la fecha de las fotos y el mínimo configurado, pero la planilla diseñada solo tenía el texto del motivo. En el ensayo se agregaron.

## Qué hay que corregir antes de la corrida real

1. En la clave: cómo se resuelven "Audio cortado" sin duración y "Falta la foto de X". Por ejemplo, abrir el reporte o mirar el formulario en lugar de leer solo el texto. Y medir el acuerdo también sobre los motivos ambiguos, no solo sobre el total.
2. En la clave: qué es "reenviado y devuelto de nuevo por otro motivo" para (b). Hay que fijarlo antes de ver los datos.
3. En la clave y en el pedido de extracción: usar el mínimo de audio de cada agencia y tipo de visita, como dice la spec. Si una agencia no tiene mínimo, solo cuenta como D el audio ausente o que no se puede reproducir.
4. En la lectura: fijar la unidad (devolución o reporte) y qué se hace con las devoluciones repetidas.
5. En la planilla: agregar opción del motivo, duración del audio, fecha de las fotos y mínimo configurado.
6. En la lectura: registrar (b) por tipo de faltante. Es un dato informativo que no cambia el umbral y sirve para decidir qué parte bloquea al enviar y qué parte avisa antes.

**Decisión:** ninguna. La corrida real de T2 sigue pendiente de la extracción de tech.
