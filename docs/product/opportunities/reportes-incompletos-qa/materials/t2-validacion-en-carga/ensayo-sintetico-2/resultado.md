---
source: synthetic
purpose: segundo ensayo de T2, no es evidencia para decidir
belief: "#13 [feature: validacion-en-carga] [value]"
created: 2026-12-21
---

# Resultado del segundo ensayo sintético de T2

Cuentas según la [lectura revisada](../lectura-resultado.md) sobre
[planilla-clasificacion.csv](planilla-clasificacion.csv).

## Cuentas

| Paso | Valor | Regla | En el ensayo |
|---|---|---|---|
| Extracción | 440 devoluciones, 6 agencias | ≥ 4 agencias | cumple |
| Muestra | 300 al azar (AG-11 74 · AG-12 62 · AG-13 49 · AG-14 48 · AG-15 41 · AG-16 26) | hasta 300 | cumple |
| Acuerdo total, ronda 1 | 87,3% | ≥ 80% | cumple |
| Acuerdo en ambiguos, ronda 1 | 72,1% (61 filas ambiguas) | ≥ 80% | **no cumple → se ajusta la clave y se reclasifican las ambiguas** |
| Ajuste de la clave | En "Falta la foto de X" se mira el formulario de la ola de la visita, no el vigente: en dos agencias el formulario cambió entre olas | una vez | — |
| Acuerdo, ronda 2 | total 91,3% · ambiguos 91,8% | ≥ 80% | cumple |
| Categorías finales | D 144 · N 93 · X 42 · S 21 | — | — |
| Base de (a) | 237 | ≥ 150 | cumple |
| **(a)** detectables al enviar | **60,8%** (144 / 237) | ≥ 60% | cumple por una fila |
| Base de (b) | 137 filas D con "sí" o "no" (7 sin dato) | — | — |
| **(b)** el shopper tenía el original | **57,7%** (79 / 137) | > 50% | cumple |

**En el ensayo daría `passed`**, y la decisión sería continue: test de usabilidad con 5
shoppers (T4).

## Datos informativos (no deciden)

| Dato | Valor |
|---|---|
| (a) en agencias y tipos de visita **con** mínimo | 66,5% (n = 179) |
| (a) en agencias y tipos de visita **sin** mínimo | **43,1%** (n = 58) |
| (a) por reporte (primera devolución de cada uno) | 59,5%; hay 33 devoluciones repetidas |
| (a) con los ambiguos como los clasificó cada una | 60,9% y 60,2% |
| D / total sin S | 51,6% |
| (b) contando "devuelto de nuevo por otro motivo" como sin dato | 54,7% (9 filas) |
| (b) audio | 60,6% (43 / 71) |
| (b) fotos faltantes por cantidad | 65,6% (21 / 32) |
| (b) foto sin fecha | 46,7% (14 / 30) |
| (b) foto con otra fecha | 25,0% (1 / 4) |
| Devoluciones D por audio corto con duración mayor a cero | 27, algunas pueden ser visitas cortas de verdad |

## Lo que muestra el ensayo

1. **La clave revisada funcionó como se diseñó.** El acuerdo en los ambiguos no llegaba,
   la regla obligó a ajustar la clave, y la reclasificación lo subió al 91,8%. Ahora el
   resultado ya no depende de quién clasifica: las dos clasificadoras dan 60,9% y 60,2%.
   En el primer ensayo, la diferencia entre ellas era de 61% a 70%.
2. **(a) pasa raspando, y lo que la baja son las agencias sin mínimos.** Con mínimo da
   66,5%; sin mínimo, 43,1%. La regla nueva hace eso a propósito: sin mínimo, la app no
   detecta un audio corto. Pero entonces los datos históricos subestiman lo que
   detectaría el producto con los mínimos sugeridos de la spec. Si la corrida real da
   (a) cerca del 60%, conviene leer la cifra con mínimo antes de descartar A1.
3. **Por reporte, (a) queda debajo del umbral** (59,5%). La unidad acordada es la
   devolución, así que no cambia el resultado, pero muestra que una parte de lo
   detectable son reportes que vuelven varias veces.
4. **El patrón de (b) por tipo se repite.** Al igual que en el primer ensayo, el
   shopper conserva más seguido el audio y las fotos faltantes por cantidad que las
   fotos con problemas de fecha. Al ser un segundo ensayo inventado con supuestos
   parecidos, la coincidencia no confirma nada: es el supuesto del generador, no un
   hallazgo.
5. **Un hueco nuevo:** el formulario de una marca puede cambiar entre olas. El pedido de
   extracción debería traer la versión del formulario de cada visita.

**Decisión:** ninguna. La corrida real de T2 sigue pendiente de la extracción de tech.
